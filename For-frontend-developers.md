# For frontend developers
## Important CSS classes
There are several classes you can use:
- clear: simply sets 'clear: both'
- dialog: used for dialogs (see Dialogs for more detail)
- visible: 'display: both'. Usually used in combination with .dialog (since Dialogs are hidden with display: none by default)
- closeDialog: used for the close button in dialogs (see Dialogs)

## Dialogs
Dialogs are done like this:

    <div class="dialog" style="width: _dialog's width_;">
        <div class="closeDialog"></div>
        _dialog content here_
    </div>


main.css will then automatically place div.closeDialog on the right side and give it a fitting background image (16x16 px).
The dialog will be invisible by default. To make it visible, add the class 'visible'. It's important you do it that way and not show it manually, because ui.js will remove that class when the user clicks on closeDialog.

## Naming guidelines
Guidelines only valid for frontend programming:
- IDs are not only the name of the element, but contain the whole path. Example:

    <div id='outerBox'>
	<div id='outerBox-innerBox'>
	    <div id='outerBox-innerBox-anotherBox'>
	        Text
	    </div>
	</div>
    </div>