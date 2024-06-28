# Settings
The settings page provides a way for the user to change a variety of options. The settings page can be accessed via the menu and the pause menu. The settings page allows the settings data to be saved and loaded the next time the game is opened. Finally, the settings container tab consists of three tabs, which are Graphics Audio and Controls.  

## Loading Settings Data
The settings data is stored in order to keep track of the settings for each individual user. The settings data is saved locally in a ```.save``` file after holding down the back button in the settings. Since the SaveManager is an autoloaded file, the settings will be loaded once the user reopens the game.  

The data is stored in a dictionary and is extracted and loaded with the use of the following code snippet.
```gdscript
func load_settings_data():
	if not FileAccess.file_exists(SETTINGS_SAVE_PATH):
		return

	var save_settings_data_file = FileAccess.open_encrypted_with_pass(SETTINGS_SAVE_PATH, FileAccess.READ, password)
	var loaded_data : Dictionary = {}

	while save_settings_data_file.get_position() < save_settings_data_file.get_length():
		var json_string = save_settings_data_file.get_line()
		var json = JSON.new()
		var _parsed_result = json.parse(json_string)
		
		loaded_data = json.get_data()
	
	SettingsSignalBus.emit_load_settings_data(loaded_data)
	loaded_data = {}
```

## Container Tab 
1. [Graphics](#graphics) 
2. [Audio](#audio)
3. [Controls](#controls) 

### Graphics
In the graphics tab the user can change the window settings, resolution settings and show fps settings. There are four modes for the window settings, namely Full-screen, Windowed, Borderless Windowed and Borderless Full-screen. The resolution can be changed to 1920 x 1080, 1280 x 720 and 1152 x 648. The show FPS option allows the player the turn on the fps meter in the game and to turn it off. 

### Audio
The audio tab consists of three settings options. The audio is divided into three audio busses, namely the Master, Music and SFX bus. The Master bus is the main audio bus, which means that setting this to 0% will turnoff all audio in the game. The Music bus controls all of the music tracks that we have made. The SFX bus controls the sound effects that are integrated into our game. The user can change an audio option by dragging the slider. 

### Controls
The controls tab enables the user to rebind hotkeys. For example, the user can change the hotkey for the ```use_item``` action by pressing the button on the right-hand side of the action and then pressing a key that the user wants the action to be binded to. 