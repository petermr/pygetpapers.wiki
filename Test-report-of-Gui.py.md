### Tester1: Radhu Ladani
### OS: Windows 10
### Date: 29th April 2021
#### Prerequisites
- git pull the repositories: CEVOpen, dictionary, opendiagram

#### Open `gui.py`file (`\openDiagram\physchem\python\gui.py`)
- Make changes to the `gui.py` file such that the HOME directs to your home directory. And in most cases, the home directory is your project directory. It should look like this:
```
        DICTIONARY_HOME = "/Users/DELL/dictionary"
        CEV_DICTIONARY_HOME = "/Users/DELL/CEVOpen/dictionary"
```
- Save the changes in the `gui.py` file.
#### Run `gui.py` in my case at path `C:\Users\DELL\Radhu\openDiagram\physchem\python` on commandline 
- Commandline: `C:\Users\DELL\openDiagram\physchem\python>python gui.py` It should look like this:
```
ROOT .
master <class 'tkinter.Tk'> . {'!application': <__main__.Application object .!application>} ['_Misc__winfo_getint', '_Misc__winfo_parseitem', '__class__', '__delattr__', '__dict__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattr__', '__getattribute__', '__getitem__', '__gt__', '__hash__', '__init__', '__init_subclass__', '__le__', '__lt__', '__module__', '__ne__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__setitem__', '__sizeof__', '__str__', '__subclasshook__', '__weakref__', '_bind', '_configure', '_displayof', '_getboolean', '_getconfigure', '_getconfigure1', '_getdoubles', '_getints', '_grid_configure', '_gridconvvalue', '_last_child_ids', '_loadtk', '_nametowidget', '_noarg_', '_options', '_register', '_report_exception', '_root', '_subst_format', '_subst_format_str', '_substitute', '_tclCommands', '_tkloaded', '_w', '_windowingsystem', 'after', 'after_cancel', 'after_idle', 'anchor', 'aspect', 'attributes', 'bbox', 'bell', 'bind', 'bind_all', 'bind_class', 'bindtags', 'cget', 'children', 'client', 'clipboard_append', 'clipboard_clear', 'clipboard_get', 'colormapwindows', 'columnconfigure', 'command', 'config', 'configure', 'deiconify', 'deletecommand', 'destroy', 'event_add', 'event_delete', 'event_generate', 'event_info', 'focus', 'focus_displayof', 'focus_force', 'focus_get', 'focus_lastfor', 'focus_set', 'focusmodel', 'forget', 'frame', 'geometry', 'getboolean', 'getdouble', 'getint', 'getvar', 'grab_current', 'grab_release', 'grab_set', 'grab_set_global', 'grab_status', 'grid', 'grid_anchor', 'grid_bbox', 'grid_columnconfigure', 'grid_location', 'grid_propagate', 'grid_rowconfigure', 'grid_size', 'grid_slaves', 'group', 'iconbitmap', 'iconify', 'iconmask', 'iconname', 'iconphoto', 'iconposition', 'iconwindow', 'image_names', 'image_types', 'keys', 'lift', 'loadtk', 'lower', 'mainloop', 'manage', 'master', 'maxsize', 'minsize', 'nametowidget', 'option_add', 'option_clear', 'option_get', 'option_readfile', 'overrideredirect', 'pack_propagate', 'pack_slaves', 'place_slaves', 'positionfrom', 'propagate', 'protocol', 'quit', 'readprofile', 'register', 'report_callback_exception', 'resizable', 'rowconfigure', 'selection_clear', 'selection_get', 'selection_handle', 'selection_own', 'selection_own_get', 'send', 'setvar', 'size', 'sizefrom', 'slaves', 'state', 'title', 'tk', 'tk_bisque', 'tk_focusFollowsMouse', 'tk_focusNext', 'tk_focusPrev', 'tk_setPalette', 'tk_strictMotif', 'tkraise', 'transient', 'unbind', 'unbind_all', 'unbind_class', 'update', 'update_idletasks', 'wait_variable', 'wait_visibility', 'wait_window', 'waitvar', 'winfo_atom', 'winfo_atomname', 'winfo_cells', 'winfo_children', 'winfo_class', 'winfo_colormapfull', 'winfo_containing', 'winfo_depth', 'winfo_exists', 'winfo_fpixels', 'winfo_geometry', 'winfo_height', 'winfo_id', 'winfo_interps', 'winfo_ismapped', 'winfo_manager', 'winfo_name', 'winfo_parent', 'winfo_pathname', 'winfo_pixels', 'winfo_pointerx', 'winfo_pointerxy', 'winfo_pointery', 'winfo_reqheight', 'winfo_reqwidth', 'winfo_rgb', 'winfo_rootx', 'winfo_rooty', 'winfo_screen', 'winfo_screencells', 'winfo_screendepth', 'winfo_screenheight', 'winfo_screenmmheight', 'winfo_screenmmwidth', 'winfo_screenvisual', 'winfo_screenwidth', 'winfo_server', 'winfo_toplevel', 'winfo_viewable', 'winfo_visual', 'winfo_visualid', 'winfo_visualsavailable', 'winfo_vrootheight', 'winfo_vrootwidth', 'winfo_vrootx', 'winfo_vrooty', 'winfo_width', 'winfo_x', 'winfo_y', 'withdraw', 'wm_aspect', 'wm_attributes', 'wm_client', 'wm_colormapwindows', 'wm_command', 'wm_deiconify', 'wm_focusmodel', 'wm_forget', 'wm_frame', 'wm_geometry', 'wm_grid', 'wm_group', 'wm_iconbitmap', 'wm_iconify', 'wm_iconmask', 'wm_iconname', 'wm_iconphoto', 'wm_iconposition', 'wm_iconwindow', 'wm_manage', 'wm_maxsize', 'wm_minsize', 'wm_overrideredirect', 'wm_positionfrom', 'wm_protocol', 'wm_resizable', 'wm_sizefrom', 'wm_state', 'wm_title', 'wm_transient', 'wm_withdraw']
items dict_keys(['country', 'ethics', 'invasive', 'plant_part', 'parkinsons'])
listbox master .
option {'box': None, 'var': None, 'text': 'output XML', 'on': 1, 'off': 0, 'default': 1, 'brief': '-x', 'full': '--xml'}
ONVAL 1
master .
KW {'default': 1}
def PY_VAR4
checkvar 1
option {'box': None, 'var': None, 'text': 'output PDF', 'on': 1, 'off': 0, 'default': 0, 'brief': '-p', 'full': '--pdf'}
ONVAL 1
master .
KW {'default': 0}
def PY_VAR5
checkvar 0
option {'box': None, 'var': None, 'text': 'output metadata CSV', 'on': 1, 'off': 0, 'default': 0, 'brief': '-c', 'full': '--makecsv'}
ONVAL 1
master .
KW {'default': 0}
def PY_VAR6
checkvar 0
option {'box': None, 'var': None, 'text': 'no download', 'on': 1, 'off': 0, 'default': 1, 'brief': '-n', 'full': '--noexecute'}
ONVAL 1
master .
KW {'default': 1}
def PY_VAR7
checkvar 1
option {'box': None, 'var': None, 'text': 'output SUPP', 'on': 1, 'off': 0, 'default': 0, 'brief': '-s', 'full': '--supp'}
ONVAL 1
master .
KW {'default': 0}
def PY_VAR8
checkvar 0
option {'box': None, 'var': None, 'text': 'make sections', 'on': 1, 'off': 0, 'default': 0, 'brief': '-z', 'full': '--sections'}
ONVAL 1
master .
KW {'default': 0}
def PY_VAR9
checkvar 0
master .
```
- After this `tk window` open with such options including:
   - `output dir` for output folder where numbers of paper will download
   - `create dictboxes` for query term selection  such as `country`, `ethics`, `invasive`, `plant_part`, `parkinsons`
   - `output XML`, `output PDF`, `output metadata CSV`, `no download`, `output SUPP`, `make sections` this different checkbox provide result according user's cretareia.
   - `maximum hits(-k)` option provide user's to download specific number of papers 

![tk](https://user-images.githubusercontent.com/70321942/116505136-c3b84300-a8d7-11eb-81f6-33ea4be92463.PNG)

#### Example query
- Once you select your query it's give following auto generate query on commandline:
```

