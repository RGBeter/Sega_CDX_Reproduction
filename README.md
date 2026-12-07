# Sega_CDX_Reproduction
Reproduction schematics and PCB of the Sega CDX Main board

![Front](https://github.com/RGBeter/Sega_CDX_Reproduction/blob/main/CDX_FRONT_KICAD.png)
![Back](https://github.com/RGBeter/Sega_CDX_Reproduction/blob/main/CDX_BACK_KICAD.png)

# Build Notes

WARNING: 315-5619 Appears to have multiple pinouts, some with pins 56 and 58 set to VCC, and others with them set to GND. If your donor 315-5619 has these pins set to VCC, you MUST lift them and solder a wire connecting both to pin 24. Not doing this creates a roughly 10 ohm short between VCC and GND and could damage the 315-5619

These PCBs are NOT FULLY TESTED! I HAVE ONLY TESTED MEGA DRIVE FUNCTIONALITY AND YOU BUILD THESE AT YOUR OWN RISK. They SHOULD work as they were designed through tracing the original PCB, but bugs may appear and should be disclosed in the issues tab if encountered. Building these requires skills in microsoldering, QFP soldering, hot air rework, and Mega Drive troubleshooting.
It is highly recommended you start with a set of known working parts from a donor MegaDrive. VA1, VA1.8 and VA3 Model 2 Sega Genesis/MegaDrive can provide all of the necessary custom chips needed for the mega drive portion of this build. Obtaining A CDX or late Funai Sega CD Model 2 is required due to Sega's use of 315-5619.

Support is not officially provided by RGBeter with building or debugging these PCBs.

# Production Notes
Sega used a strange 6 layer stackup that caused issues in noise performance with the CDX. This PCB has an updated 6 layer board stackup that should improve noise characteristics while preserving the original trace routing when possible.

"CDX_FAB.zip" Contains gerber files to fabricate your own boards, do note that these do not contain BOM or POS files for PCBA, and you will need to generate them for your specific manufacturer of choice from the KiCad source files.
