In the Genero Desktop Client (GDC), there is a right-click option on tables whereby you can select actions such as Copy Cell, Copy Visual Table.  However there is no built-in action to Copy Entire Table to the clipboard.

The technical reason for this is that the front-end client only has access to the rows that are currently displayed.  If there are 1000 rows in the array, only the 10 to 20 rows that are being displayed are sent to the front-end client.  As you scroll up/down, only then are additional rows sent to the front-end client as required to be displayed.  So the front-end client isn't able to add all the rows to the clipboard as it doesn't know what they are.

Hence if you want to copy all the rows of a table to the clipboard, you have to do some coding.  Fortunately it is not many lines of code.  I have incorporated it in the fgl_zoom https://github.com/FourjsGenero/fgl_zoom example, look for the ON ACTION copyall, that is in fgl_zoom.4gl.  Below I will give a walkthrough of that code ...

Add your action ...

    ON ACTION copyall

The technique uses multi row select.  If multi row selection is already enabled, make a copy of the currently selected rows so that they can be restored when we are finished

    IF m_zoom.multiplerow THEN
        CALL l_selected.clear()
        FOR i = 1 TO l_row_count
            LET l_selected[i] = d_da.isRowSelected("data",i)
        END FOR
    ELSE

Turn on multi row select if it is not turned on already

        CALL d_da.setSelectionMode("data",1)
    END IF

Select all rows for multi row select

    CALL d_da.setSelectionRange("data",1,-1,1)

Create a string from all the selected row

    LET l_datatocopy =  d_da.selectionToString("data")

If using GDC, set the clipboard to this string

    CASE ui.Interface.getFrontEndName() 
        WHEN "GDC"
            CALL ui.Interface.frontCall("standard","cbset",l_datatocopy,ok)

With GWC, we can't copy to clipboard yet.  One technique is to open a window with a single textedit.  The user can then select and copy from this textedit

        WHEN "GWC"
            OPEN WINDOW clip WITH FORM "fgl_zoom_webcopy" ATTRIBUTES(STYLE="fgl_zoom", TEXT="Select All and Copy to Clipboard")
            INPUT BY NAME l_datatocopy ATTRIBUTES(WITHOUT DEFAULTS=TRUE, ACCEPT=FALSE)
            LET int_flag = 0
            CLOSE WINDOW clip
        END CASE

Now put the array back how it was.  So unselect all the rows

    CALL d_da.setSelectionRange("data",1,-1,0)

If there were previously selected rows, select them again

    IF m_zoom.multiplerow THEN
        FOR i = 1 TO l_row_count
            CALL d_da.setSelectionRange("data",i,i,l_selected[i])
        END FOR
    ELSE

otherwise disable multi row select

        CALL d_da.setSelectionMode("data",0)
    END IF


Using this technique, users can copy entire arrays of data to the clipboard, where the most common usage is to then paste into Excel.

