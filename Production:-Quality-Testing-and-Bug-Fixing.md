17/4/25:
The muzzle flash was bugged. Kept repeating and not moving with the gun
UPDATE: The problem is solved. The muzzle flash is instantiated and made as a child of the attack point, located at the barrel of the gun. I also created a muzzleFlashDuration so the muzzle flash doesn't repeat.

8/5/25:
I had some issues with GitHub while playing the game on Windows. I spent so long working on a Mac at home that playing it on Windows is buggy. The Pause Menu doesn't work, time doesn't freeze, and buttons do not work properly.
UPDATE: Problem solved. The issue was caused by a different screen size, as the monitor I used when working on Windows is much bigger than my Mac. The Pause Menu not working is only caused when I play from the Unity Editor.
However, new issue has been found when the game is built. The pause menu and settings menu do not work at all,