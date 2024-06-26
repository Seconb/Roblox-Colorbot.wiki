Below is a full guide to each and every section of the config. Originally featured in the config.txt itself, but moved here so that the config.txt isn't so crowded.

# Change to any key in the keybinds list (check keybind_list.txt)
AIM_KEY = Shift

# Change between toggling and holding with the A1M_KEY. By default, pressing A1M_KEY toggles the aimbot on and off. If you press F5, it'll only be active when holding it.
SWITCH_MODE_KEY = F5 (set to disabled to turn off)
UPDATE_KEY = F6 (set to disabled to turn off)

FOV_KEY_UP = ctrl+] (set to disabled to turn off)
FOV_KEY_DOWN = ctrl+[ (set to disabled to turn off)
CAM_FOV = 95
AIM_FOV = 70
# Don't make AIM_FOV bigger than CAM_FOV. Keep the CAM_FOV fairly large, AIM_FOV is the only one that controls how blatant it is.

# Speed on the X and Y axes. Please note that your mouse's DPI and your Roblox in-game sensitivity will highly impact this.
AIM_SPEED_X = 0.4
AIM_SPEED_Y = 0.4
# High speeds can cause stuttering and shaking, so don't go too high.

# Aim smoothening, makes plays look more legit. CREDITS TO ANDREWDARKYY FOR MAKING THE ORIGINAL METHOD
SMOOTHENING = enabled/disabled
SMOOTH_FACTOR = 1

# You probably don't have to change this, but if it aims too far to the left, decrease the X offset. If it's too far to the right, increase it.
# If it aims too high up, increase the Y offset. If it aims too far down (doesn't hit headshots), decrease the Y offset.
AIM_OFFSET_X = 7
AIM_OFFSET_Y = 10

# Triggerbot! Automatically shoots. To disable, change TRIGGERBOT to disabled.
TRIGGERBOT = enabled/disabled
TRIGGERBOT_DELAY = 0
TRIGGERBOT_DISTANCE = 10
# Delay before shooting to look legit. 80 - 100 is recommended.
# TRIGGERBOT_DISTANCE is how close it needs to be to auto shoot. You probably don't have to change it.

# Set the color of enemies to aim at. Yellow, Blue, Pink/Magenta/Purple, Green, Cyan, Red, Black, or Aimblox (for Arcade and Competitive only).
COLOR = (put a color here)
# If you're playing Bad Business, use 0000ff with outline transparency set to 0.
# NOTE: BLACK IS NOT RECOMMENDED IT WILL AIM AT RANDOM THINGS, RED IS ALSO NOT RECOMMENDED FOR ARSENAL

# Make a custom color using: [Custom Color Guidee](https://github.com/Seconb/Roblox-Colorbot/wiki/Custom-Color-Guide). Remember to change COLOR to custom.
UPPER_COLOR = 0, 0, 0
LOWER_COLOR = 0, 0, 0 # these are the color values for black, so you need to change them according to the guide linked above.

# Hides the menu entirely, note that you won't be able to tell if the colorbot is on or not and will have to use Task Manager to close it
HIDE_CONSOLE = enabled/disabled