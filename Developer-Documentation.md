## Features to Add
- At the start of each brush stroke, the filter will be applied to a copy of
the bitmap. Alpha will be zero across the copy, which is visually layered over
the source. Drawing will increase the alpha of the copy based on pixel
intensity. The surface is merged when the stroke ends.
- Make scrollbars automatically appear in display canvas area for scrolling
it up/down easier when zoomed in.
- Can't zoom into the mouse position yet. Would be nice.
- Publish extra brushes.
- Help, documentation, and tutorials.
- Handle localization.
- Presets.
- Keep all the original alpha values of the effect so you can use them to
limit the alpha increase of a brush stroke.
- Scale and rotate with a matrix at the same time so rotation can work.

## Features to Consider
- Dynamics based on mouse speed or direction
- Dynamics based on a full stroke
- Save the last viewed directory for adding brushes
- Option to make lines between strokes with the image. Option to set the
density of the brush drawing like this.
- Some way to set the rotation origin, which is currently the center of the
image.
- Dynamics based on each brush stroke. Each stroke has beginning settings
and some incremental effect. At least consider alpha.
- Hold a button to trigger mouse_move event continuously so the brush
redraws in-place.
- Consider setting presets and a button to reset to default.

## Refactoring
- Look for TODO stuff left over and do it.  
- Move all the fancy customized code out of the Designer file and into an
appropriate model.  
- Move the Utils to the non-constructor, non-events methods, or move them
to Utils.  
- If you're bored, look for alternatives to using the entire
PresentationCore dll just to read input keys.
- Find all the vital functionality in the gui code and extract it.

## Change Log
No releases have been made yet.

## How to add new content
- To add new embedded brushes, add to Resources.Designer.cs and add to the
list in the form's code-behind constructor method.  
- To add new controls, add to the form designer. Then, set up MouseEnter for
tooltip and ValueChanged for trackbars. Trackbars with text labels will need
to update the text in ValueChanged. All text and tooltips should be registered
through the Globalization resources file.  
- To add a new persistent setting, add to PersistentSettings class and its
constructors. In form's code-behind, add to InitInitialToken(),
InitTokenFromDialog(), and InitDialogFromToken().  