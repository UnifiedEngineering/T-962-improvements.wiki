
<img width="677" height="423" alt="Image" src="https://github.com/user-attachments/assets/21e3b546-0d10-4b47-a4f3-70d71e5c766b" />

Parametric Profiles.  Here's a different approach to modifying Reflow Profiles, by changing parameters in a systematic way.  Here's highlight of this firmware.

- Easy way to fine tune profiles for variations due to ambient temperatures, SMD components sizes, PCB size changes, varying solder paste characteristics, or other considerations.

Parametric Profile Features
- Seven fully editable reflow profiles
- 13 user editable profile parameters, plus title length up to 19 characters
- All changes are saved to EEPROM.
- Default profiles can be restored, if needed.

Other improvements

When running a reflow profile...
- History is maintained on display until user manually exits back to main menu or restarts another reflow run 
- Reflow Phases are shown on display as a status message (preheat, soak, reflow, cooldown)
- Countdown timers for phases and from total reflow runtime.
- Improved PID Tuning, with interpolation between all data points over entire profile (both up and down slopes) 
- Some bug fixes included

Some screenshots

Edits enabled for all selectable Reflow Profiles

<img width="657" height="441" alt="Image" src="https://github.com/user-attachments/assets/df073664-01a7-4e24-9c04-06e6d19e0969" />

Profile Edit Options

<img width="659" height="450" alt="Image" src="https://github.com/user-attachments/assets/e817acdf-fbc7-4ebc-8bf8-1c5db157246a" />

Edit Parameters Scrolling Menu with scrollbar

<img width="647" height="445" alt="Image" src="https://github.com/user-attachments/assets/7b6299e0-5779-4af8-ae3e-524677941fd7" />


<img width="559" height="371" alt="Image" src="https://github.com/user-attachments/assets/22ffa4c5-5be8-480e-8e66-8421a0a0ec58" />


<img width="551" height="369" alt="Image" src="https://github.com/user-attachments/assets/208988e1-f539-4032-8241-4f50d452c336" />


Rename Profile Menu

<img width="534" height="388" alt="Image" src="https://github.com/user-attachments/assets/84d3ab3d-6e99-4112-8473-2e16716605ed" />

Restore Defaults

<img width="497" height="347" alt="Image" src="https://github.com/user-attachments/assets/930bb86c-e5e6-4ba7-9f91-17b982aeed79" />

Reflow Run Completed cycling message on Status line



Firmware Release PP.12.20.25: HEX File Download:

[firmwarePP12_20_2025.zip](https://github.com/user-attachments/files/24275685/firmwarePP12_20_2025.zip)

Firmware Installation Considerations

- No affect on Setup values saved to EEPROM.  All oven setup settings are retained.
- This firmware **does** overwrites any Custom 1 and Custom 2 temperature values stored in EEPROM with default parameters.
- Upon boot of this firmware, program checks for any previous installs, if not, this firmware writes default profile parameters to EEPROM.
- Recommend, immediately after flashing firmware, turning off power switch, disconnect ISP ground wire and FTDI serial programmer, then do a power-on boot.

Profile Support Info:

- Solder Paste Datasheets with manufacturer's guidance on adjusting reflow profiles... 

[Amtech Syntech_LF_42Sn58Bi.pdf](https://github.com/user-attachments/files/24275689/Amtech.Syntech_LF_42Sn58Bi.pdf)

[Amtech_4300 63Sn37Pb.pdf](https://github.com/user-attachments/files/24275690/Amtech_4300.63Sn37Pb.pdf)

[Amtech_NC_31_42Sn57Bi.pdf](https://github.com/user-attachments/files/24275691/Amtech_NC_31_42Sn57Bi.pdf)


Final thoughts...

PID re-tuning was done for later model unmodified T-962 oven with exhaust vent duct.  Tuning should be good for other models too.   This firmware seems pretty bullet proof to me, but there might be something I missed or didn't fully test.  Post comments if you have any problems.   Enjoy.