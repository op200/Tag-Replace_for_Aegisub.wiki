# Script Loading
### Installed Version
Place the Lua files in `C:\Program Files\Aegisub\automation\autoload`.

### Portable Version
Place the Lua files in `.\automation\autoload`.

***

# Declaration
![Replacement Type Declaration Illustration](https://github.com/user-attachments/assets/5eea9ea2-2e86-4401-a9a6-7e7a9995f0d8)    
![File Inclusion Types and Preprocessor Command Types Usage Illustration](https://github.com/user-attachments/assets/50ec8754-e872-41cb-8e3e-158e0fd35301)  
### Template replacement execution declaration line
The special effect of this line starts with `template`, followed by n(n>=1) class values after `@`, and m(m>=0) mode values after `#`   
Values are separated by `;`  
For example  
`template@abc;class123;temp456#`  
`template@class#findtext`  
`template@class#cuttag;append`
### Template content declaration line
The special effect of this line starts with `beretag`, followed by n(n>=1) class values after `@`  
Values are separated by `;`  
For example  
`beretag@class1`  
`beretag@one;two;three`
### Preprocessing command declaration line
The special effect of this line starts with `template#ppcode`  
Expressions in the text will be executed, and the return value of the expression will not have any effect  
The execution priority of this type of line is higher than the template replacement declaration line, so it can refer to other Lua scripts and preprocessing as shown in the figure
### Command declaration line
The special effect of this line starts with `template#code`  
Expressions in the text will be executed, and the return value of the expression will not have any effect  
The execution priority of this type of line is the same as the template replacement declaration line

***

# Interaction Logic
### Text replacement
![Text replacement execution after demonstration diagram](https://img2.imgtp.com/2024/04/25/PfCXuP5z.png)  
The template line will only be read and executed by the script when it is in the commented state. When executing, it traverses all beretag lines and performs replacement operations on beretag lines containing any identical class  
All character values of mode can be seen on the Wiki homepage  
After the beretag line is executed, it will be commented, and it will be restored after initialization  
The text of the template starts with `{...}{...}`, it will find the content in beretag that matches the content in the first `{}` (supports [Lua regular expressions](https://www.lua.org/manual/5.1/manual.html#5.4.1)), replace the found part with the content in the second `{}`, and finally append the text after the second `{}` after `}`  
### Keyframe replacement
![Keyframe Replacement Illustration](https://github.com/user-attachments/assets/bd7469bb-a2a0-4b8e-bb36-52e5ce18fcd3)  
As shown in the figure, the newly added keyframe line will start from the start time of the template content declaration line, one frame per line  
The template content declaration line must have a `\pos()` tag to indicate the starting position  
The template content declaration line can have `\fscx` `\fscy` `\frz` `\org` tags to indicate the starting value, if not, the default starting value is `\fscx100\fscy100\frz0\org(pos_x,pos_y)`  
If `$forcefps ~= false or $forcefps ~= nil`, use the value of `$forcefps` as a reference for the time to insert each frame, otherwise use the fps value in the keyframe text  
### Subtitle cache
Users can insert any number of lines into `$subcache` in the expression  
When encountering a line with recache mode, the cache line will be released, if it is not append mode, it will be inserted after this temp line  
Do not perform `table.insert($subcache,...)` in the template replacement execution declaration line, otherwise it will lead to uncertain number of insertions

***

# Variables and Expressions
**Global variables and reserved keywords can be expanded with `$` as the header**  
All global variables are stored in the `user_var` table variable, which can be called in the expression
### Expression
The part enclosed by `!!` in the executed line will be expanded as an expression (essentially a [Lua anonymous function](https://www.lua.org/manual/5.1/manual.html#2.4.2))  
**Do not declare global variables in the expression**, for example `!var=123!` `!_G.var=123!`  
The content following `return` in the expression will be expanded into the text, for example `!local a=123 return a*3!` is equivalent to expanding `369`
### Built-in variables
`sub` or `$sub` A reference to Aegisub's subtitles interface  
`$kdur={0,0}` The value following the \k tag  
`$begin=find_event(sub)` The first line of the [Events] type line  
`$temp_line` The key of the currently read template line  
`$bere_line` The key of the currently read beretag line  
`$bere_text` The text currently being replaced  
These variables are for the convenience of users to use relative data, for example, you can read the text content of the current template using `sub[$temp_line].text`  
  
~~`$keyfile=""` is used to store the path of the keyframe file~~  
> [!CAUTION]
> `$keyfile` was removed in `v1.7`

`$keytext=""` is used to store the content of the keyframe file. When `$keytext~=""`, `$keyfile` becomes invalid and the content in `$keytext` is read as the input for keyframe mode  
> Supports format `Adobe After Effects 6.0 Keyframe Data`, exported by mocha as `After Effects Transform Data [Position, Scale, Rotation] (*.txt)`  
> ~~Essentially, this writes `$keytext` to a cache file, and `$keyfile`'s value will be changed to the path of that file~~  
> Starting from `v1.7`, cache files are no longer used; instead, the string variable is processed directly  
> When using `$keytext`, you can paste the entire keyframe file directly, and `\N` will be replaced with newline characters

`$keyclip=""` is used to store the content of the keyframe file, applied to mask tracking  
> Supports format `shake_shape_data 4.0`, exported by mocha as `Shake Rotoshape (*.ssf)`


`$forcefps=false` The fps value when forcibly inserting keyframes, otherwise use the fps value in the keyframe file
  
`$subcache={}` Used to store subtitle cache lines, which will be released when encountering recache mode

`$cuttime: table` Stores variables that control `cuttime`
* `accel` Control acceleration
* `interpolate(current_time, total_time, start_value, end_value, tag)` Interpolation function, rewrite to customize the interpolation method
  
`$deepCopy(input_table)` Enter a table and return a deep copy of the table

`$debug(text, to_exit:bool)` Display input content in Aegisub dialog box

`$postProc(line)` operates on `line` through user rewriting for post-processing after replacement

`$classmixProc(first, second)` Control the mixing process in `classmix` mode
> See the source code for detailed usage

`$colorGradient(line_info, rgba, step_set, tags, control_points, pos)` input parameters, writes the gradient-applied lines to `$subcache`  
> Parameters with default values can be filled with `nil` or omitted if the syntax is correct

> line_info: `table` or `int`  
> When `table`, it is `{x1:float, y1:float, x2:float, y2:float, line_num:int}`, where the first four items are the coordinates of the diagonal of the subtitle rectangle, specifying the line number to apply the gradient, the default value of `line_num` is `$bere_line`  
> When `int`, it specifies only the line number

> rgba: `table` `#rgba == 4`  
> rgba[i]: `string` or `table`  
> When `string`, the value is in the format allowed by `util.extract_color`  
> When `table`, the value is the same as the return value of `util.extract_color`  
> See [util - Aegisub Manual](https://aegi.vmoe.info/docs/3.2/Automation/Lua/Modules/util/)

> step_set: `table`, `{x_step:float, y_step:float, expand:float|table}`  
> Set the step values and rectangle edge expansion values. The default values are `{width+1, height+1, 0}`  
> When `expand` is a `table`, its expansion applies to `{x1, y1, x2, y2}`

> tags: `table`, `{color_tag:str, alpha_tag:str}`  
> Sets color tag and alpha tag, default is `{"c", "1a"}`

> control_points: `table`, with 4 elements for bilinear interpolation at the corners, or with 6 or more elements for bezier curve interpolation control points  
> Default is `{rgba1:[str,table], rgba2:[str,table], rgba3:[str,table], rgba4:[str,table]}`

> pos: `table`, `{x, y}`  
> Controls the coordinates of the new line position, default is `{line.x, line.y}`, note that the default value is not the value in the `\pos` tag, but the original position of the subtitle line

`$getTagCut(text: str)` Enter a string and return a table cut into the order of occurrence of the tags `{{text: str, is_tag: bool, num: int}, ...}`  
> e.g. `$getTagCut("1{22}333{}{}")` -> `{{"1", false, 1}, {"{22}", true, 1}, {"333", false, 2}, {"{}", true, 2}, {"{}", true, 3}}`

`$cmdCode(cmd: str, popen: bool)` Call command line  

`$pyCode(cmd: str, popen: bool)` Call Python code through the command line  
> cmd: `str`  
> The content of the py code to be passed, example: `cmd="import matplotlib.pyplot as plt;x=[1,2,3];plt.plot(x,x);plt.show()"` to generate a line chart

> popen: `bool`  
> By default, the standard output is output to the cmd, and the return value is a bool value indicating whether the execution was successful. If it is `true`, the output is returned.

### Reserved keywords
`$` `start` `mid` `end` `kdur`  
If what follows `$` is not other reserved keywords, it will be expanded to `user_var.`  
The function of these keywords is similar to the [Karaoke Templater inline variables](https://aegisub.org/docs/latest/automation/karaoke_templater/inline_variables/#automatic-variants) function, but it only takes effect when replacing `\k` tags
### Custom global variables
Write key-value pairs into the `user_var` table variable, you can simulate global variables in ASS  
For example `!user_var.new_var=123!` `!$new_var=345!`
### Custom local variables
When you need to use local variables to temporarily store data, use the local keyword for modification, which is essentially [the Lua local keyword](https://www.lua.org/manual/5.1/manual.html#2.1)  
For example `!local line=sub[$bere_line] karaskel.preproc_line(sub, $meta, $styles, line) return line.top!`
### Custom functions
Because of [the characteristics of Lua variables](https://www.lua.org/manual/5.1/manual.html#2.3), variables can directly serve as a reference to anonymous functions, so global variables can be used directly as functions  
For example  
```
!$fun1 = function() return "ABC" end! -- Declaration of functions
!retur
```