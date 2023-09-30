# Holborn info

## Debugger

Debug prompt : `>`  
Whenever the debugger discovers a command error (i.e. non hex input) or an execution error (i.e. double break point) it will respond with a question mark and the prompt `? >`

### Break points

Break points are only effective in RAM, and for instructions. The given address must be the first byte of an instruction, since the instruction is replaced by a restart-instruction, after the commands GO + JUMP and restored whenever a break point is encountered. 

### Debug Commands 

Command items are enclosed in angle brackets `<>`, the brackets should not be typed in. Command items are separated by a space. Items enclosed in square brackets, enclose optional quantities. 

Commands are terminated and executed by a carriage-return('CR') The "Back-space" will delete one character from the input string (not from screen), and the "Delete" will delete the entire line.

Abbreviations:

| Abbreviation  | Meaning       
| ------------- |:---------------------|
| A1            | address (hex)        |
| A2            | address (hex)        |
| D             | data (hex)           |
| N             | number (hex)         |
| B             | base (hex * 256)     |
| DA            | device address (hex) |

| Command&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| Meaning       
| ------------------------- |:---------------------|
|`C <A1> <A2> <N>`          |Compare the contents of two blocks of memory. A1 and A2 are the starting addresses while N specifies the number of bytes.|
|`F <A1> <A2> <D>`          |Fill memory with data byte D from address A1 to A2.|
|`M <A1> <A2> <D>`          |Move memory A2 -> A1, N is the block length.|
|`S <A1> <Dl> <D2>..<Dn>`   |Stores the given data bytes<br/>D1 in location A1<br/>D2 in location A1 + 1<br/>Dn in location A1 + n.|
|`D <A1> <N>`|Display the contents of memory locations on the terminal, starting at the given address, A1, for the given number of bytes, with N in blocks of 16 x 16 bytes. Continue with any character except the termination character 'Q'. |
|`D <A1>`|Display the contents of memory location A1, with the opertunity to change it. A carriage-return, either alone or after the new contents, is typed in will cause the next sequential location to be displayed. A 'Q' (for Quit) followed by a carriage return will terminate the command. |
|`R`|Display all registers. |
|`R <REG>`|Display specified register. If it is desired to change the contents of that register, the new contents can be typed in. A carriage return either alone or after new contents, will cause the next register to be displayed. A 'Q' followed by a carriage-return will terminate the command. This register values are saved values by a Break, and will be valid by a Go of Jump command.|
|`A <A1> [<N>]`             |Set Allowe, same as the Display command. Will only be executed after a break or with the <K> command.|
|`A`                        |Disable Allowe.|
|`P <N>`                    |Set display stack pointer; same as the allowe command, only with A1 = stack pointer.|
|`P`                        |Disable pointer display.|
|`K`                        |Execute the valid A and/or P command.|
|`X`                        |Interrupt display<br/>00 is disabled<br/>01 is enabled<br/>If it is desired to change the status, enter the number corresponding to the desired status after the display; otherwise simply hit carriage return.|
|`I <DA>`                   |Input from device address DA with an input instruction and display the byte.|
|`O <DA> <D> [<UB>]`        |Output byte D to device address DA. When UB (upper byte) is not given the contents of the internal UPPER-BYTE is used to place its contents on the address bus. (bits 8 to 15) Otherwise UB is used.|
|`U <D>`                    |Upper byte. D is used to fill the internal UPPER-BYTE.|
|`G`                        |Go-branch to the last stored PC, this continueing program execution where it was last interrupted. All registers are restored. Breakpoint(s) are filled in or enabled.|
|`J <A>`                    |Jump-unconditionally to address A1. All registers are restored. Breakpoint(s) are filled in or enabled.|
|`N [<N>]`                  |Next-causes the execution of the next machine instruction, starting at the current PC and displays all registers after each instruction. After a Next command, typing a carriage return will cause execution and tracing of the next instruction.|
|`H <A1> [<N>]`             |Hardware break.<br/>When, after "GO or JUMP" command the CPU-address bus contains the address A1, the user program will be interrupted. The address A1 as well as all the registers are displayed. When N is given, the program execution will not be interrupted until the Nth time the break point address A1 is met.|
|`B[n] <A1> <B> [<N>]`      |Set Software break point.<br/>Set the next free break point. If n is given (n = 1 - 7) release this break point and then use it. The break point will be set at address A1 with base B. (The physical address is A1 + B x 256). If N is given, the program will not be interrupted at this point, until the Nth time this break point is encountered.|
|`B`                        |Release all Break points. If n is given, release break point n. (n = 1 - 7).|
|`BD`                       |Display all break points.|
|`Z [<N>] <B>`              |Fill segment register.<br/>Fill all segment registers (0 - 15) with the given base B. If N is given, only the segment register specified by N will be filled with the given base B. N can be 0 to F (Hex) or 0 to 15.|
|`LF`                       |Floppy Load Command and jump to 2100H. Default setting.<br/>`Address = 2000H`<br/>`Base    =  100H`<br/>`Length  =  400H`<br/>`Track   = 0`<br/>`Sector  = 0`<br/>`Head    = 0`<br/>`Unit    = 0`<br/>`Command = read`|
|`LF [options]`             |Floppy command with options.<br/>Notice: Options are kept in memory at the same locations as the default values. They are valid until they are changed by the load-command.<br/>Options: Option indentifiers must be typed in:<br/>`<A => <Address> hex`<br/>`<B => <Base> (hex * 256)`<br/>`<L => <Length> (hex)`<br/>`<T => <Track> (hex)`<br/>`<S => <Sector> (1-8/1-26)`<br/>`<H => <Head> (0 or 1)`<br/>`<U => <Unit> (0 - 3)`<br/>`<R>   Command is Read`<br/>`<W>   Command is Write.`<br/>`<D => <D><S> Density is double or single`<br/><br/>A valid Command is<br/>`LF T = 1A L = 400 A = C000 B = 200 H = 1 U = 0 R S = 2 D = S`<br/>This means:<br/>Read (R) from Unit 0 (U = 0)<br/>Head (side) 1 (H = 1)<br/>Track 1A (T = 1A).<br/>Sector 2 (S = 2)<br/>Density is single (D = S)<br/>400 Hex. bytes in to memory on address C000H with Base 200H. The physical memory address is 2C000H. Density is single.|
|`LS`                       |Serial load command and jump to 2100H. Default setting. Same as LF, with serial device A.|
|`LS [options]`             |Serial load command with options. Same as LF with options<br/>Unit 0 = Serial device A<br/>Unit 1 = Serial device B.|

