# How Snakey Works

## Styles
Every style has a style ID, which might look something like: `snakey.example`.  
Two styles cannot have the same ID. Once a style is added, you can use it then and there. 
Snakey manifests have the extension `.snakey` or `.snakey.json`. You can see what makes up a manifest [[here|How-to-create-a-manifest]].

### Components
Styles can have sub-styles or components which serve as an addition to the parent style.  
Components can either be referenced in the style manifest as built-in, or be external.  
External components **must** have the parent style present in Snakey before it can be added.
When the parent style is getting deleted, the components with it will also be deleted.

### Settings
Style settings are served as `:root` variables in which stylesheets can access them and be used.
These settings will be in front of the style, but not in front of the components in it.