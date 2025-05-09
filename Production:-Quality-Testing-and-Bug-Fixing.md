17/4/25:
The muzzle flash was bugged. Kept repeating and not moving with the gun
UPDATE: The problem is solved. The muzzle flash is instantiated and made as a child of the attack point, located at the barrel of the gun. I also created a muzzleFlashDuration so the muzzle flash doesn't repeat.

8/5/25:
I had some issues with GitHub while playing the game on Windows. I spent so long working on a Mac at home that playing it on Windows is buggy. The Pause Menu doesn't work, time doesn't freeze, and buttons do not work properly.
UPDATE: The problem is solved. The issue was caused by a different screen size, as the monitor I used when working on Windows is much bigger than my Mac. The Pause Menu does not work only when I play from the Unity Editor.
However, a new issue was found when the game was built. The pause menu does not work, buttons can't be clicked, and it looks like time is not frozen when the game is paused.