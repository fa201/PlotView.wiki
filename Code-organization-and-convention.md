# Code organization
A modular approach is attempted to get shorter files. Additional classes are built to reduce the size of objects.

# Convention
## Formatting
PEP-8 limit of 80 characters is not considered.

## Functions
Always start with a verb followed by nouns and additional information if needed. Names of instances must not be used, instead the descriptives names of the object should be used. -> `GUI` or `Application` for root window.

### Start of name
* Change message of status -> `set_`
* For widget creation -> `create_`
* Prepare something -> `setup_` or `define_`
* Plot one or several curves or update a plot -> `plot_`


### End of name
* Tabbed panel in notebook -> `_tab`
* Modification of curve out of Curve class -> `_curve`

## Variables
Composition in classes links main GUI class to lower level classes. Master class of widget -> `self.parent`

### Constants
Always with UPPER CASE.

### End of name
* Frame or Labelframe -> `_frame`
* Button -> `_btn`
* Checkbox -> `_cbox`
* Radio button -> `_radio`
* Label -> `lbl`
* Related to a directory -> `_dir`
* Related to a file -> `_file`


 
read / write: apply to files only
get / set: apply
curve: apply to CSV curves or Curve objects
 
Curve objects:
* input_points: point data read from CSV file.
* points: point data ready for plotting after a possible processing (offset, shift, etc.)
* is_shown: flag for visibility of curve on plot
* line_color, line_width, line_style, line_marker