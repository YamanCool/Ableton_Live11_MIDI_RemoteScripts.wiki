# Ableton Live 11 MIDI RemoteScripts

## Modified MackieControl Scripts

### Changes in 'ChannelStripController.py'

* Channel Bank switch offset added
* Missing def 'handle_control_switch_ids' added

### Changes in 'const.py'

* List 'channel_strip_control_switch_ids' corrected
* 'NUM_CHARS_PER_DISPLAY_LINE' deleted

### Changes in 'MackieControl.py'

* Def 'receive_midi' corrected

### Changes in 'MainDisplay.py'

* Characters per display line corrected

### Changes in 'MainDisplayController.py'

* Characters per display line corrected
* Display test deleted

### Changes in 'SoftwareController.py'

* Missing def 'update_follow_song_button_led' added

### Changes in 'Transport.py'

* Def 'handle_user_foot_switch_ids' added
* Cursor LEDs switching added
* Zoom Button LEDs behaviour corrected
* Def 'update_follow_song_button_led' deleted
* Def 'toggle_follow' deleted


***


## Modified MackieControl Scripts for iCon Platform M+/Platform D2:

### General changes

* 'TimeDisplay.py' deleted because of new Time mode for Display
* Shift, Ctrl, Option, Alt simplified: only Shift and Ctrl necessary

### Changes in 'ChannelStrip.py'

* Exclusive Arm with Master switch added
* Exclusive Solo with Master switch added

### Changes in 'ChannelStripController.py'

* Channel Bank switch offset added
* Missing def 'handle_control_switch_ids' added
* Added def 'can_view_returns': assignment mode Returns only in Assignment mode Pan
* Def 'can_flip': flip only in Assignment mode Pan (also for Returns) and for Plug-ins parameter

### Changes in 'const.py'

* New Master switch: 'SID_MASTER' in 'function_master_switch_ids'
* New switch for Time mode: 'SID_DISPLAY_TIME' in 'display_switch_ids'
* New switch for Metronome: 'SID_FUNC_METRONOME' in 'software_controls_switch_ids'
* New switches for Loop Start and Loop End: 'SID_MARKER_LOOP_START' and 'SID_MARKER_LOOP_END' in 'marker_control_switch_ids'
* List 'channel_strip_control_switch_ids' corrected
* 'g7_seg_led_conv_table' deleted because of new Time mode for display
* 'NUM_CHARS_PER_DISPLAY_LINE' deleted
* SID values >= 120 are new values for Master switch functions

### Changes in 'MackieControl.py'

* Def 'receive_midi' corrected and extended: Assignment mode switches together with Master switch
* Added def 'master_is_pressed'
* Added def 'set_master_is_pressed'
* Added query for Display Time in 'handle_display_switch_ids' and deleted query for 'SID_DISPLAY_SMPTE_BEATS'
* Deleted 'TimeDisplay.py' in def 'init' because of new Time mode for display

### Changes in 'MainDisplay.py'

* Characters per display line corrected

### Changes in 'MainDisplayController.py'

* New Time mode for display: Position + SMPTE
* Characters per display line corrected
* Display test deleted

### Changes in 'SoftwareController.py'

* Missing def 'update_follow_song_button_led' added

### Changes in 'Transport.py'

* New switches: 'SID_MARKER_LOOP_START' and 'SID_MARKER_LOOP_END'
* Set Song tempo with Master switch added
* Zoom LED blinking function added (Platform M+ doesn't supports MIDI Note on blinking)
* Def 'update_follow_song_button_led' deleted
* Def 'toggle_follow' deleted

### Bugs in Platform M+ Firmware

* Display rows swapped (MainDisplay.py)
* To switch the Arm LED on you have to send the MIDI Message twice (ChannelStrip.py)
* To switch the Prev Cue LED on you have to send the MIDI Message twice (Transport.py)
* To switch the Next Cue LED on you have to send the MIDI Message twice (Transport.py)
