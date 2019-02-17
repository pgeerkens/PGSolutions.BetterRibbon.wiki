### The Reset:

1. Copy the problem workbook to the sub-folder "Example Workbooks" of your directory, to enable the DEBUG pop-up.
1. Open EXCEL to a blank workbook, and open up the VBA Editor.
1. Open the (relocated) problem workbook.
1. When the DEBUG pop-up appears, hit CTRL-BREAK to break into the VBA editor. You should break at the end of the  event **Workbook_Open** in module **This Workbook**.
1. Set a *Break Point* on the first line of the **Workbook_Activate** event, and press F8.
1. Clear the *Break Point* above.
1. Open _Tools -> References_ and _deselect _**PGSolutions Dispatcher for the Office Fluent Ribbon**. Close the dialog by selecting **OK**. This close forces a releases of the (old) reference so that the new one is available.
1. Open _Tools -> References_ and _select _**PGSolutions Dispatcher for the Office Fluent Ribbon**. Close the dialog by selecting **OK**. This selection will now be to the new library instead o the old one.
1. Select **Debug -> Compile <Workbook Name>**.
1. Close the VBA Editor.
1. ***Save*** the workbook; and close it.
1. Reopen the workbook to test the reset above.

### Clearing an *invisible* break-point in a VBA Project

Occasionally an *invisible* break-point will appear in a VBA Project, due to neglecting to clear them all before closing the workbook. This can be cleared as follows:

When hitting the *break-point* (which will not show in the left-hand margin):

1. Press **CTRL-BREAK** twice.
1. Save the workbook.
1. continue working.

This particular *invisible* break-point should now be cleared.