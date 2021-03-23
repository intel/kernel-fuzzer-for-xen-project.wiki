# Generate json from Windows kernel debug info

1. Download Volatility3 from https://github.com/volatilityfoundation/volatility3/releases/latest
2. Build it: `python3 setup.py build`
3. Boot your Windows VM
4. Run `vmi-win-guid name <vm_name>`

```
# vmi-win-guid name windows10
Windows Kernel found @ 0x3400000
	Version: 64-bit Windows 10
	PE GUID: d3f646971046000
	PDB GUID: 3fcc539ff307dd2d9c509206d352b9aa1
	Kernel filename: ntkrnlmp.pdb
```

Note the PDB GUID and Kernel filename

5. Use Volatility3's pdbconv to grab the PDB and convert it to JSON:
```
python3 volatility3/volatility/framework/symbols/windows/pdbconv.py \
    --guid 3fcc539ff307dd2d9c509206d352b9aa1 \
    -p ntkrnlmp.pdb \
    -o windows10.json
```

# Fuzzing a kernel driver with source-access

When you have the ability to recompile your target you can use the standard `cpuid` harness to mark the beginning and end of the code you want to fuzz. Follow the setup steps from the official Microsoft documentation to set up the Visual Studio environment for WDK: [Download the Windows Driver Kit (WDK)](https://docs.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk). You can take a look at the [testmodule_win](https://github.com/intel/kernel-fuzzer-for-xen-project/blob/master/testmodule_win) sample driver that includes the `cpuid` harness you can compile into your target:

```
TITLE kfx harness

.code
;void harness(void);
harness PROC
	push rax
	push rbx
	push rcx
	push rdx
	mov rax,13371337h
	cpuid
	pop rdx
	pop rcx
	pop rbx
	pop rax
	ret
harness ENDP

;void harness_extended(int magic_mark, unsigned long long address, size_t size);
harness_extended PROC
	push rax
	push rbx
	push rcx
	push rdx

	mov r9,rdx
	shr rdx,32
	mov r10,rdx

	mov rax,rcx
	mov rcx,r8
	cpuid

	mov rax,r10
	mov rcx,r9
	cpuid

	pop rdx
	pop rcx
	pop rbx
	pop rax
	ret
harness_extended ENDP

END
```

Make sure you enable loading of the test kernel module in your VM by running the following commands and then rebooting your VM:
```
bcdedit /set nointegritychecks on
bcdedit /set testsigning on
```

The setup and fuzzing phase are the same as when fuzzing Linux. In order to override the default built-in Linux sink points, you can specify `--sink` on the `kfx` command line to specify the functions you want to report as crash. For example, in the following we'll report all calls to KiDispatchException as a crash to AFL:

```
AFL_KILL_SIGNAL=15 ./AFLplusplus/afl-fuzz -i input -o output -- \
    ./kfx --domain windows10 --json ~/windows10.json \
    --address 0xffffde8cd4144800 \
    --input-limit 69 \
    --input @@ --ptcov \
    --sink KiDispatchException
```

# Fuzzing the kernel (or kernel-driver) with no source-access

If you don't have the ability to recompile your target you can use `breakpoints` as your harness. You will want to use `windbg` to set the breakpoints in your target that will mark the beginning and end of the code you are fuzzing. To be able to attach windbg remotely to your VM you'll need 2 Windows VMs: one that you will fuzz (target VM) and the other where you are running `windbg`. The VM config for both needs to contain the option `serial = 'pty'` and you'll need `socat` installed.

1. Boot your VM that will run `windbg`, start `windbg` and press `CTRL+K` to open the debug menu, select COM as your target and hit OK.
2. Boot your target VM, open a `cmd.exe` prompt with Administrator privileges and run:

```
bcdedit /debug on
bcdedit /dbgsettings serial debugport:1 baudrate:115200
```

3. Reboot your target VM.
4. Run `scripts/serial-bridge.sh` from this repository with the names of the VMs. For example `./scripts/serial-bridge.sh windows10-1 windows10-2`.
5. As the target VM is booting the `windbg` session will activate.
4. Select the `Debug -> Break` option in `windbg` to activate debugging (you can also wait till Windows finished booting completely).
5. Place your breakpoint(s) into the target (for example `bu sioctl!SioctlDeviceControl`)
6. Resume the VM `Debug -> Go`
7. Trigger the execution of your target
8. When the start breakpoint is caught by `windbg` note what the first byte is at your target RIP
9. Resume the VM `Debug -> Go`
10. Start kfx in dom0 with `--setup --harness breakpoint --start-byte <first_byte>` where <first_byte> is the byte you found above in hex (for example `0x48`)
11. Trigger the execution of your target again
12. kfx will catch when the breakpoint triggers now instead of windbg
13. You can start fuzzing your target




