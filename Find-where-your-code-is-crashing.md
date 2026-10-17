This tutorial will help you find where and why your VEX V5 robot code crashed using only the on-screen error message.

VEX V5 frameworks such as PROS, VEXcode, and vexide don't give specific line numbers or file names after a crash; instead, they provide a hexadecimal address number describing the buggy code's location in the robot's memory. You can use the Visual Studio Code extension Symbolizer for VEX V5 to turn this number into something more useful for humans, revealing the exact line where your code crashed.

## Install the Visual Studio Code extension

Symbolizer for VEX V5 is available in the VS Code extension marketplace and can be installed alongside the PROS or VEX Robotics (VEXCode) extensions:

<https://marketplace.visualstudio.com/items?itemName=vexide.symbolizer-for-vex-v5>

Installing this extension will allow you to find the location where your code crashed.

## Identify the address

The address numerically encodes where your code crashed and can be easily identified as the string of letters and numbers on the second line of the V5 brain's display during a crash. It usually begins with <samp>38</samp> or <samp>78</samp>.

Here are some example error screens and their corresponding addresses. Click on a screenshot to expand it.

| VEXcode | PROS | vexide |
|---------|------|--------|
| [![A VEXcode program displaying a memory permission error](https://github.com/vexide/symbolizer-for-vex-v5/blob/main/images/crash.png?raw=true)](https://github.com/vexide/symbolizer-for-vex-v5/blob/main/images/crash.png?raw=true) | [![A PROS program displaying a data abort exception](https://github.com/user-attachments/assets/0ba5c57b-16f7-4165-97ab-0d3e2d8a33a0)](https://github.com/user-attachments/assets/0ba5c57b-16f7-4165-97ab-0d3e2d8a33a0) | [![A vexide program displaying a data abort exception](https://github.com/user-attachments/assets/0eef9c1e-6d1e-454b-b6f6-893261427aeb)](https://github.com/user-attachments/assets/0eef9c1e-6d1e-454b-b6f6-893261427aeb) |
| <p align="center">In this example, the address is <samp>03800128</samp>.</p> | <p align="center">In this example, the address is <samp>3801bd4</samp>.</p> | <p align="center">In this example, the address is <samp>0x3800ed0</samp>.</p> |

Sometimes there might be multiple numbers that look like addresses on an error screen, but there's no harm in trying more than one if you're not sure which to use.

## Find the buggy code

In Visual Studio Code, press <kbd><kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd></kbd> (Windows, Linux) or <kbd><kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd></kbd> (macOS) to open the command selector. Then, select "Jump to Address" and enter the address displayed on the brain's screen. The editor will then move the cursor to the crash's location.

![The "Jump to Address" command, which reveals the crash location in the editor](https://github.com/vexide/symbolizer-for-vex-v5/blob/main/images/jump-to-address.gif?raw=true)

If you're using PROS or vexide and are still stumped after following this guide, make sure to also check out [these instructions](https://github.com/vexide/symbolizer-for-vex-v5/wiki/Review-a-debug-log-after-a-crash) which describe how to obtain and use a debug log to find the indirect causes of a crash.