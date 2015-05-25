### Hxml files generation
### Type generation
Create new types through the sidebar's context menu or command palette.  
![](https://github.com/r3a1ay/helper/blob/master/img/haxe/create_type.png) 
### Implement interface
Press **ctrl+shift+1** inside class with interface to implement all variables and methods.
![](https://github.com/r3a1ay/helper/blob/master/img/haxe/implement.png) 
### Override method
Press **ctrl+shift+1** inside class to override selected method.
![](https://github.com/r3a1ay/helper/blob/master/img/haxe/override_method.gif) 
### Auto import
Press **ctrl+I** on a qualified class name to shorten it and generate the import statement. Safe to use if the class is already imported.  
![](https://github.com/r3a1ay/helper/blob/master/img/haxe/auto_import.gif) 
### Organize imports
Press **ctrl+shift+h, ctrl+shift+o** to add missing, remove unused and sort imports.  
![](https://github.com/r3a1ay/helper/blob/master/img/haxe/org_imports.png)  
All three operations are optional. You can customize the command by passing these arguments:  

Argument | Description | Default
--- | --- | ---
`add` | add missing imports | `true`
`sort` | sort imports | `true`
`remove` | remove unused imports | `true`
`auto_remove` | automaticaly remove all suggested unused imports | `false`

### Generate fields
Press **ctrl+shift+1** on word to generate variable or method.  
![](https://github.com/r3a1ay/helper/blob/master/img/haxe/gen_var.gif)  
![](https://github.com/r3a1ay/helper/blob/master/img/haxe/gen_func.gif)

### Generate property
1. Move your cursor on the variable name, press **ctrl+shift+1** to convert variable to property. 
1. Move your cursor on the property name or declaration, press **ctrl+shift+1** to generate variable. 
1. Move your cursor on the property declaration, press **ctrl+shift+1** to generate getter and setter.  

![](https://github.com/r3a1ay/helper/blob/master/img/haxe/gen_prop.gif)  
If you don't want to group getter and setter with property, you can set `haxe_group_property_and_accessors` setting to `false`.  
You can change the number of blank lines between property, getter and setter in `haxe_bl_property` setting.  

### Extract local variable
Select a code inside a method and press **ctrl+shift+1**.  
![](https://github.com/r3a1ay/helper/blob/master/img/haxe/extract_var.gif) 

### Code snippets
Edit your classes (check the cool snippets, like `for`).  
![](https://github.com/r3a1ay/helper/blob/master/img/haxe/snippet.png)  
You can use these shell variables in snippets:  

Variable | Description
--- | ---
$HX_W_ORB | **w**hitespaces before **o**pening **r**ound **b**racket
$HX_K_W_ORB | **w**hitespaces between **k**eyword and **o**pening **r**ound **b**racket
$HX_ORB_W | **w**hitespaces after **o**pening  **r**ound**b**racket
$HX_W_CRB | **w**hitespaces before **c**losing **r**ound **b**racket
$HX_CRB_W_C | **w**hitespaces between **c**losing **r**ound **b**racket and **c**olon
$HX_W_C | **w**hitespaces before **c**olon
$HX_C_W | **w**hitespaces after **c**olon
$HX_W_OAB | **w**hitespaces before **o**pening **a**ngle **b**racket
$HX_OAB_W | **w**hitespaces after **o**pening **a**ngle **b**racket
$HX_W_CAB | **w**hitespaces before **c**losing **a**ngle **b**racket
$HX_W_CM | **w**hitespaces before **c**o**m**ma
$HX_CM_W | **w**hitespaces after **c**o**m**ma
$HX_W_A | **w**hitespaces before **a**ssignment
$HX_A_W | **w**hitespaces after **a**ssignment
$HX_W_AR | **w**hitespaces before **ar**row
$HX_AR_W | **w**hitespaces after **ar**row
$HX_W_SC | **w**hitespaces before **s**emi**c**olon
$HX_W_TD | **w**hitespaces before **t**riple **d**ot
$HX_TD_W | **w**hitespaces after **t**riple **d**ot
$HX_W_OCB | **w**hitespaces before **o**pening **c**urly **b**racket
$HX_CCB_W | **w**hitespaces after **c**losing **c**urly **b**racket