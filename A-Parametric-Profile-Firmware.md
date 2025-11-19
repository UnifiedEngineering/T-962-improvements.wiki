 <img width="692" height="444" alt="Image" src="https://github.com/user-attachments/assets/5f525b6b-fd90-4f41-84f5-b11f4152b5fc" />


Parametric Profiles.  Here's a different approach to modifying Reflow Profiles, by changing parameters in a systematic way.  Here's highlight of this firmware.

- Easy way to fine tune profiles for variations due to ambient temperatures, SMD components sizes, PCB size changes, and varying solder paste characteristics, less than optimum PID tuning, or other considerations.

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
- Some bug fixes included

Some screenshots

  Edits enabled for all selectable Reflow Profiles

  <img width="657" height="441" alt="Image" src="https://github.com/user-attachments/assets/76b7c713-db3a-4275-8de0-bd4484fbf4c3" />

  Profile Edit Options

  <img width="659" height="450" alt="Image" src="https://github.com/user-attachments/assets/c36f518b-c922-41a4-bd3d-f9825d40cda5" />

  Edit Parameters Scrolling Menu with scrollbar

  <img width="647" height="445" alt="Image" src="https://github.com/user-attachments/assets/c8c6c6ea-6621-4748-ad13-f21dd4b6cd6c" />
  <img width="559" height="371" alt="Image" src="https://github.com/user-attachments/assets/171cc48f-f555-4a40-8895-e5fa6b3e10f1" />
  <img width="551" height="369" alt="Image" src="https://github.com/user-attachments/assets/fc53d63b-c573-41b1-b2b2-37d92200c057" />


  Rename Profile Menu

  <img width="534" height="388" alt="Image" src="https://github.com/user-attachments/assets/84d3ab3d-6e99-4112-8473-2e16716605ed" />


  Restore Defaults

  <img width="497" height="347" alt="Image" src="https://github.com/user-attachments/assets/930bb86c-e5e6-4ba7-9f91-17b982aeed79" />


  Reflow Run Completed cycling message on Status line

  <img width="697" height="483" alt="Image" src="https://github.com/user-attachments/assets/c651a6a5-581e-4ca7-ab1f-c9c25affb817" />
  <img width="728" height="497" alt="Image" src="https://github.com/user-attachments/assets/dee27514-b67f-4e49-bb59-dfe9bdf23b3f" />
  <img width="676" height="452" alt="Image" src="https://github.com/user-attachments/assets/c76d0ad3-4609-4f21-b9af-929dba22b52e" />




  -- Firmware Release PP.11.18.25: HEX File Download:

  [firmware_PP_11_18_25.zip](https://github.com/user-attachments/files/23616322/firmware_PP_11_18_25.zip)

  --Firmware Installation Considerations

  - No affect on Setup values saved to EEPROM.  All oven setup settings are retained.
  - This firmware **does** overwrites Custom 1 and Custom 2 temperature values previously stored in EEPROM.
  - Upon boot of this firmware, program checks for any previous installs, if not, this firmware writes default profile parameters to EEPROM.
  - Immediately after flashing firmware, recommend turning off power, disconnect ISP ground and FTDI serial programmer, then do a power on boot.

  Profile Support Info:

  - Solder Paste Datasheets with manufacturer's guidance on adjusting reflow profiles... 

    [Amtech_Syntech_LF_42Sn58Bi.pdf](https://github.com/user-attachments/files/23616354/Amtech.Syntech_LF_42Sn58Bi.pdf)

    [Amtech_4300 63Sn37Pb.pdf](https://github.com/user-attachments/files/23616356/Amtech_4300.63Sn37Pb.pdf)

    [Amtech_NC_31_42Sn57Bi.pdf](https://github.com/user-attachments/files/23616358/Amtech_NC_31_42Sn57Bi.pdf)