This page will explore different ways of following a specification to build a product, it will look at tips and tricks for using Quadient Inspire and complete one of the Assessments Quadient assigns in their ‘Inspire Designer Basic’ qualification.

## Chapters

1. [Introduction](https://github.com/conniealeighton/QuadientWiki/wiki#introduction)
2. [Handling Fixed Length Data](https://github.com/conniealeighton/QuadientWiki/wiki#reading-the-data)
3. [Layout](https://github.com/conniealeighton/QuadientWiki/wiki#layout)
4. [Flow Areas](https://github.com/conniealeighton/QuadientWiki/wiki#flow-areas)
5. [Styling](https://github.com/conniealeighton/QuadientWiki/wiki#styling)
6. [Page Number](https://github.com/conniealeighton/QuadientWiki/wiki#page-number)
7. [Creating A Table](https://github.com/conniealeighton/QuadientWiki/wiki#creating-a-table)
8. [Overflow](https://github.com/conniealeighton/QuadientWiki/wiki#overflow)
9. [Further Styling](https://github.com/conniealeighton/QuadientWiki/wiki#further-styling)
10. [Further Pages](https://github.com/conniealeighton/QuadientWiki/wiki#further-pages)
11. [Data Transformer](https://github.com/conniealeighton/QuadientWiki/wiki#data-transformer)
12. [Page Logic](https://github.com/conniealeighton/QuadientWiki/wiki#page-logic)
13. [Tiding Up](https://github.com/conniealeighton/QuadientWiki/wiki#tiding-up)

## Introduction

The wiki page has been written as a document to be followed along with rather than read as a stand-alone page. I would therefore recommend you download the following file and follow along and create this letter with me.

Use the following link to download all the files you need to follow this page.

[Follow this link](https://drive.google.com/drive/folders/1Duvoo1wXVh1PLC52FAeP-Rv1huNZ8R0h?usp=sharing)

Take a look at the BillingInformation PDF file. This is the product we're hoping to create: 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/FinishedProduct.png" width="60%" height="60%">


You will note that there are 4 different customers with individualised bills; Jesse Jameson, Robert Nelson, Ghandalf Smith, and Sandra Wilkinson. 

Jesse only has bills for calls, whereas Robert is billed for both calls and internet connection, so we will have to be careful when we create this document to make sure that, for example, Jesse doesn't receive any pages with internet bills.

## Handling Fixed Length Data

### Reading the Data

In the files you just downloaded you will see ‘Telecom.txt’ text document. This will contain all the telecom data for the recipients of the bill.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/TelecomData.png" width="60%" height="60%">

In this file you can see all the different customers and the calls and/or internet they are due to be billed for. This format is called fixed-length. However this information is of no use to us in this format. Let’s begin by organising this data. 

### Getting Started

So we’ve seen what our ‘Client’ is looking for and we’ve looked at the data we’ll be using, time to open up our Inspire Designer.

Opening Inspire Designer should automatically open up a new workflow. On the left of the page you should see a list of all the modules available. Select the 'Data Input' module at the top of the list and drag it onto the main workflow.

A Data Input module is used for reading data, great for our .txt file! 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/DataInput.png" width="60%" height="60%">

Now double click the Data Input module to examine its properties.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/DataInputSettings.png" width="60%" height="60%">

This is where we will import our data. Click the "..." icon to locate the data file. Select the ‘Telecom.txt’ file. We have now imported our data. 

Now we must choose a ‘Root array name’, I would recommend choosing something that represents the data well. A good example might be ‘Telecom’ for a root array name. 

Finally we must choose a ‘File type’. For this data type we will choose ‘FixedLengthFields’. A fixed-length record is one in which every field has a fixed length. This will become more clear when we go onto the ‘Properties’ tab.

### Properties

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/DataInputProperties.png" width="60%" height="60%">

The above image shows the ‘properties’ tab of a fixed length record.

There will be several types of record. You may have noticed on the PDF that it had three kinds of data; the details of the recipient, the calls and the internet data. Therefore you must select ‘Multiple record types’. 

Then select ‘Creates new key’, this is shown by the arrow in the below image


<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/DataInputPropertiesArrow.png" width="60%" height="60%">

**Note: You will see this 'create new' icon pop up a lot when adding a new data**

We will need three keys for our three data types.

The first word on each line identifies which of the three data types it belongs to. Notice every line begins with either ‘ID’, ‘Call’ or ‘Net’. 

Enter the key field size as 2, this means the DataInput will read the first two characters of every line and determine the data type from it. So it will read either; 'ID', 'Ca' or 'Ne' and the DataInput can now extrapolate data type of the line from this information.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/KeyValue.png" width="60%" height="60%">

Now let's look at all the fields inside the ID record, these can be seen in the ‘Data_Structure_Description.pdf’ you downloaded earlier. You can see that:

*  An ID has: an ID, Name, Street, City, ZIP, Period, Calls Count, Calls Price, Net Count, Net Price
*  A call has: a Number, Date, Time, Units and Price
*  The net has: a Date, Time, Data Size and Price

Select the ID record type and click the ‘Creates a new field’ button on the bottom right of the Properties tab. Name this first field ID, it must have a start position (called ‘Offset’) of 3 and a size of 10, as shown on the Data_Structure_Description.pdf we just opened.

Looking at the PDF the second field is ‘Name’, so create another new field using the same button on the bottom left. Give this field an offset of 14 and a size of 16.

This is what your tab should look like so far. 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/KeyValueRecordDef.png" width="60%" height="60%">

If you complete the data input by following the PDF your data should look like this: 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/KeyValueRecordDefComplete.png" width="60%" height="60%">

Great! Now the input module can understand our data. It is able to sort the data and understand what each field on every line is referring to. For a more readable view of the data, select the ‘Data Structure’ tab.

## Layout

### Connecting the Layout

Now we need to create the layout of the letter. Once again we need to look the modules on the left and under ‘Design Inputs’ select 'Layout' and drag it onto the workflow.

Now select the node on the Data Input module and connect it to Layout module as shown below.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/ConnectingLayout.png" width="60%" height="60%">

Now the DataInput is connected to the Layout so the Layout can access the data we have just inputted. 

Let’s try and create the header as shown on the top of every page of the BillingInformation PDF we’re recreating 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/HeaderComplete.png" width="60%" height="60%">

## Flow Areas

Double click on the Layout module to look at the current layout of the document. At the moment it is blank, but not for long!

Firstly we need to create a flow area. A flow area is basically a container for specific pieces of content e.g. you would have a flow area for the logo, one for the header etc.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/FlowAreaTool.png" width="60%" height="60%">

The flow area tool is the second icon in the toolbox on the left of the Layout. Select the flow area tool and draw a flow area by dragging your mouse across the page in the layout. Try to look at the above image of the header and create the flow area in the same position as the address box. Don’t worry if it isn’t just right, flow areas are easy to move. 

You should now have a box with a blue outline on your page.

To delete a flow area simply right click and select ‘delete’.

## Styling

### Address

If you look at the layout tree on the left of the window. Under ‘Pages’, then under ‘Page 1’ you will see the flow area you have created. If you click your flow area in the Layout Tree you will see the corresponding flow area highlight on the page and vice versa.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/FlowAreaCorrespond.png">


**If you are struggling to select your flow make sure the selection tool (the mouse icon) in the top left of the screen is selected.**

If you select a flow area you can all see its position. This will display on the bottom left of the screen under 'Layout Properties'.

The brief for this project states the document we create does not need to be pixel perfect, so you can use your own judgement as to the size and position of the address flow area. You can either drag the flow area in the correct position or you can change the x and y coordinates in the Layout Properties.

### Address Fill Style

Now our flow area needs to be the same grey as shown in the PDF we are trying to recreate. To create a colour, in the layout tree find ‘FillStyles’, right click and select ‘Insert Fill Style’. 

**Note: if you're ever struggling to find something in the layout tree, press F3 to bring up a search bar**

Select your newly created fill style to bring up the Layout Properties in the bottom left. Under the 'Type' drop-down select ‘color’. This will bring up a new ‘Color’ drop-down, select ‘Create New Color’, which will display a colour wheel. For the correct shade of grey choose:

R: 235

G: 235

B: 235


You have now created a fill style with the correct shade of grey. Now you can create a border for the address flow, and fill it with our newly created color. It is recommended you always name everything in your layout tree an easily recognisable name. To rename an object press F2 and type in what you would like to rename your object, for example ‘grey’. 

### Address BorderStyle

A border style can be used to specify: 

* Borders that employ line styles and fill styles and whose corners can be designed individually.
* Fill styles for backgrounds and shadow effects.
* Margins and offsets to control the placement of border styles

Our address flow, as shown on the PDF will need a grey fill style and rounded corners. 

To create a border in the Layout Tree right click on ‘BorderStyles’ and select ‘Insert Border Style’. You can rename this object, it will be used as a border for the address flow, so something similar to ‘AddressBorder’ would be a good fit for the name.

Now we need to give our flow area this border style we are creating. Select the flow area for the address and in the Layout Properties go onto the ‘Border’ tab. Under the ‘Border Style’ drop-down select the border style you just created. And as we want our border to fill the whole flow area, under the ‘Type’ drop-down select ‘Full area’.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/AddressBorder.png">

On our newly created ‘AddressBorder’ we need to add the grey we just created to the border. Click the AddressBorder object to open its Layout Properties and select the ‘Shading’ tab. In the tab, on the ‘Fill’ drop-down select the grey you just created. 

This means any flow area with the border style we are editing will be filled with the colour we just selected.  

Your flow area should now look like this: 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/SharpCorners.png" width="60%" height="60%">

However the corners are far too sharp, if you look at the BillingInformation PDF you will note the address bar has very soft corners. We can edit this property in our AddressBorder. In the AdressBorder Layout Properties select the ‘Lines/Corners’ tab and under the ‘Corner’ drop-down select round and under 'Line fill style' select 'Blank' as there is no line border round the object. You can see this will round the corners of the flow area, but they look too round! Reduce the ‘Radius X’ and ‘Radius Y’ value from 5 to 2. Your flow area should now look like this:

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/SoftCorners.png" width="60%" height="60%">

It can feel somewhat arduous creating a fill style in order to create a border style for a flow area! The reason we create all the individual elements of the objects separately is because this process means it is easier to make large changes to many different objects without needing to edit each object individually.
If we have several flow areas using, for example, the grey we created, and our client decided they now wanted it blue, we could simply change the individual FillStyle each BorderStyle uses and it will change many different flow areas in one. Imagine you have a massive client with hundreds of different documents and they want to make one sweeping change to a colour, this is when it is important to develop each element individually. 

### Logo

Now let’s add the logo you will see in the top left of the first page of the completed PDF. This logo has been included in the QuadientTraining file. In the Layout Tree right click on ‘Images’ and select ‘Insert Image’ and find the ‘Logo.jpg’. You will now see the logo added under the ‘Images’ heading, you can now drag it onto the page into the appropriate place judging from the PDF. 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/Logo.png" width="60%">

### Recipient's Address

You will see from the BillingInformation PDF the sender’s address is:

E Company Los Angeles 
1500 Sliver Valley Av. CA 41741

You can see on the PDF head that 
"E Company

1500 Sliver Valley Av."

is left aligned and 

" Los Angeles

CA 41741"

is right aligned.

Let’s create two new flow areas for the address. One will be given the left aligned style and the second will be given the right aligned style. You can refer to the PDF as to the position of the address.

You can now paste the Clients address into the correct flow area depending on the alignment. 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/CompanyAddressFlows.PNG" width="60%">

There are two different ways you can edit the font (it should be Arial Bold 10):

1. You can edit the font using the toolbar in the top left of the page by highlighting the text and choosing the correct font style from the drop-downs. 
<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/Toolbar.png" width="60%">

2. In the Layout Tree right click ‘Text Style’ and select ‘Insert Text Style’. Select your newly created text style in the 'General' layout properties choose:
* Font Name -> Arial
* Subfamily -> Bold
* Font size -> 10 

 Name your newly created text style something representative of its content e.g. ‘Arial Bold 10’.
Highlight the text you want to change and use the drop-down on the top of the page and select your new TextStyle:

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/ChangeTextStyles.png" width="60%" height="60%">

The second option is more time consuming, but is recommended as better practice. 

We will look at paragraph styles to change the alignment of the flow areas in a later chapter. 

### Variables

Remember the data we organised earlier? Let’s use that data to print recipient’s addresses. This will vary from letter so we cannot individually type in the addresses, so let’s get the data. 

Looking at the PDF the first line of the address is the name. We can find the name variable in the Layout Tree. Expand ‘Data’ -> ‘ID’ -> ‘Value’. You should see ‘Name’ in this drop-down 

**Note: if you do not see this variable refer back to [here](https://github.com/conniealeighton/QuadientWiki/wiki#handling-fixed-length-data) where we began to organise our data and see if there is anything you missed.** 

Drag ‘Name’ onto the address flow area.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/AddressEditName.png">

Name

AddressLine1

AddressLine2

State Zip

**Phone number:** PhoneNumber

**Billing period:** BillingPeriod


<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/AddressEditComplete.png" width="60%" height="60%"> 

Now if you press F6, this will show a proof of all the letters we have. You can use the arrow buttons to go through the different pages. 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/ToolbarPageChange.png">

But this still isn’t quite right. All the variables should be Arial Bold 10, and the plain text should be Arial 10 regular. Change the font as I have in the image below: 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/AddressEditBold.png" width="60%" height="60%">

The address flow area still needs a margin, you will see on the BillingInformation PDF the recipient's address is more central to the flow area. Let’s go back to our AddressBorder in the BorderStyles of the layout tree. 
In the AddressBorder layout properties select the 'Margins' tab. Set the left margin to 15mm and the top margin as 6mm. 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/Measurements.png">

### Header
The first page we create will display all the calls. 

Create the 'Calls' heading in Arial Bold 16, use the PDF for reference for the placement of this header. 
![](https://github.com/conniealeighton/QuadientWiki/blob/master/Images/CallsHeader.png)

## Page Number

On the bottom of each page on the PDF is a page number. To create the page number create a flow area on the bottom of the page. For the correct page counter variables go into Data and then System Variables. You will see the variable ‘Page Counter’ which displays the page number. You will also see the variable ‘PagesPerRecord’ this displays how many pages on each record.  Into your new flow area drag Page Counter then write ‘of’ and then drag ‘PagesPerRecord’. It should look like this: 
<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/PageNumber.png" width="20%" height="20%">

## Creating A Table

Firstly create a flow area, it needs to be wide enough for all the headings. In the Layout properties of the new flow area ensure the width under the ‘Size’ heading is at least 190mm. The table needs to span most of the page as it does in the PDF, I would recommend about 195mm for the height. Double click the flow area so it turns pink and right click inside the flow area, select ‘Insert Table…’

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/InsertTable.png">

This will bring up a window to create your table. 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/TableOptions.png" width="20%" height="20%">

You must select: 
1. Number of columns - rows across 
2. Header rows - these appear as the first row(s) of your table 
3. Body rows - these are the rows in the middle (body) of the table. 
4. Footer rows - these appear as the final row(s) of your table 
5. Repeat body by variable - you must check this if you want any data to repeat e.g. if there are multiple rows for the same variable Variable - This is the variable the data will repeat over. We are repeating by the ‘Call’ data we inputted earlier every row must print data from each individual call record inside the data.

Our table will have; 5 columns, 1 header row, 1 body row, 2 footer rows and repeat by the ‘Call’ variable.

It is good practice to find the flow area you created and give it a descriptive name e.g. ‘CallsTable’. If you expand the table you will see all the RowSets inside of the table.
You will note the rowsets have different types in brackets after the RowSet number.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/RowSets.png" width="60%" height="60%">


* Single row - this is the most basic type of RowSet. It means that inside the RowSet there will only be the - in this case - five cells that we have created.
* Multiple rows - this means there will be single rows stored inside this Rowset. This RowSet can display any of the single RowSets inside of it.
* Repeated - this means there is a variable this RowSet will repeat by.

It can be quite difficult to view which object corresponds to the selected object in the flow area. I suggest you go select view at the top of the screen click ‘Highlight Selected Object’. If you expand the table in the layout tree you will see that the ‘RowSet (header/footer)’. Expand this and any RowSet you select will correspond to the rowset highlighted on the page.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/CorrespondingRows1.png">

In your Layout Tree select ‘RowSet (header/footer)’ and look at the Layout Properties. We can see that the header, footer and the body all have their own RowSet.
 
<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/HeaderAndFooter.png">

You will remember when we created the table it was created with two footers. This is why the footer Rowset (in my case RowSet 5) in the Layout Tree has multiple rows, because it is storing both of the footers we created. 
However as we only added 1 header the RowSet won't need to store multiple headers. This is why when you look at the header it is a single row, rather than multiple rows.

Now we need to add headings to our header;  ‘Number’, ‘Date’, ‘Call Time Beginning’, ‘Units’, ‘Price(USD)’. You can see these in the BillingInformation PDF.

The variables need to be added to the body. In the Layout Tree go into Data -> ID -> Value -> Call -> Value. In the ‘Value’ folder you will see all the corresponding variables for each heading. 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/CallVariables.png" width="60%" height="60%">


Drag each variable in the value folder below its respective heading.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/TableNoStyle.png">


If you look at the BillingInformation PDF you will notice any page with an overflow onto the next page has ‘Continues on the Next Page’ across one long column, so it doesn’t need all 5 columns. You can merge columns by highlighting them, right clicking and selecting ‘merge cells’

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/MergeCells.png" width="60%" height="60%">


In the newly merged cell on the third row type ‘Continues on the Next Page’. 

On the final row in the fourth column type:

“Calls Total

Calls Total Price” 

And in the fifth column go into Data -> ID -> Value and use the the variables:

“Calls Total

Calls Total Price” 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/CallsTotalCell.png" width="60%" height="60%">


Looking at all the flow areas in Pages -> Page 1 the flow areas look disorganised. Perhaps we should rename the flow areas so we can better navigate the document.  

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/Naming.png" width="20%" height="20%">


**Note: Remember to highlight an object and press F2 to rename it**

## Overflow

Great! But try pressing F6 to proof the document…
The problem is if there are too many call records to fit, they cut off. We need to create a second page for the overflow. 

Right click ‘Pages’ in the layout tree and select ‘Add New Page’. This new page will be for our call overflow. Rename ‘Page 1’ as ‘Calls1’ and ‘Page 2’ as ‘CallsOverflow’.

The CallsOverflow page is much more simple. Looking at the PDF of the call overflow page you will see it needs a heading ‘Calls (Continued)’, the continuation of the table and the page count. 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/CallsContinued.png" width="60%" height="60%">


On your new CallsOverflow page create a flow area for the ‘Calls (Continued)’ heading in Arial Bold 16.
You can copy and paste the page count at the bottom of the first page onto the CallsOverflow page if you don’t want to recreate it.

Finally create a large flow area for the continuation of the table from Calls1. 

Now we need to learn about the flow order tool. 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/FlowOrderTool.png" width="20%" height="20%">


This tool allows you continue an area flow. Select this tool and click the table on Calls1, then go onto the‘CallsOverflow’ page and click on the flow area you want the table to continue on. It should look like this:

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/OverFlow.png">

On the third row of the table ‘Continues on Next Page’ appears on every page even when there’s no overflow. And the ‘Calls Total’ appears on every page when we only want it to appear on the final page.

Beginning with 'Continues on the Next Page'. Expand the multiple rows RowSet, for both footers these are the same so it doesn't matter which you select. You should see two single rows inside of it. When you select either of the rows -if you turned the highlight feature described earlier on - you should see the corresponding row highlight. 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/CorrespondingRows1.png">

**You can see the RowSet which is selected in the Layout Tree will correspond to a row in the table**



Select the third row with 'Continues on the Next Page'. When you click this row you should see 'Single row' in the Layout Properties, click this drop-down and select 'Select by condition', this means we can choose a condition for the row to display. We want 'Continues on the Next Page' to display when the data will overflow onto the next page. In order to do this click the 'Creates a new Item' button and select 'Select by condition'.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/ConditionSelect.png">

This means that there are two rows inside the third row of the table that we can select conditions for. For the new RowSet we created under the 'RowSet ' drop-down select the same RowSet that the default uses, then under its 'Variable' drop-down select 'Overflow'.

The 'Default' will be the row that automatically displays if no other conditions are met. The default should be 'empty' which can be selected from the drop-down. This means that the default will be that ‘Continues on the Next Page’ will not display as it is empty. 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/SelectByCondition.png">

Let's discuss what we've just done. 

1) We can see there is already a default RowSet and we have created a new RowSet to be our conditional.
2) The default RowSet is 6 1. The default RowSet will be the RowSet we've already edited i.e. the RowSet that reads 'Continues on the Next Page'. We want the 'Continues on the Next Page' to only read on the conditional not the default, so we give the conditional this RowSet of    6 1.
3) We want our conditional RowSet to have the condition of 'overflow', meaning if the page overflows this condition will be true, so the row will display. 
4) The default is set to empty. If the condition of overflow is not met the row will be empty.

If you click F6 you will see the 'Continues on the Next Page' only displays when there is an overflow.

Now we want the final row to only display on the last page. Click through the different RowSets and make sure you know which RowSet corresponds to the fourth row and which corresponds to the third row. 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/CorrespondingRows2.png">


You will note that the Footer and the Last Footer automatically have the multiple RowSets selected rather than the specific single RowSets. For the footer RowSet select the single row that corresponds to the third row, and for the Last Footer select the single row that corresponds to the fourth row in the table.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/NewHeaderAndFooter.png">

Now we can see that the footer (RowSet 6) will display on every page as the footer and the last footer (RowSet 7) will display only as the final footer. We have changed the footers from multiple rows to specific RowSets.

## Further Styling

Now we've created our table we need to style it.

Using the same method as we did for the address bar create a new border style giving the table the same grey fill and rounded corners.

* Your table header should be Arial Bold 11. 
* Your footer should be Arial Regular 10.
* Your last footer should be Arial Bold 10.
* Your body should be Arial Regular 10. It also must be centre aligned. You can centre align text by either:
1) highlighting the text you want to edit and selecting the 'Aligns paragraph centre' button. 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/CentreAlign1.png">

2) Or you can create a new paragraph style by right clicking 'ParagraphStyles' in the layout tree selecting 'Insert Paragraph Style' creating a new paragraph style. Be sure to give rename it clearly e.g. 'centre align text'. 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/CentreAlign2.png">

Click you new paragraph style and in the Layout Properties in the 'General' tab under the 'Alignment' drop-down select 'Center'.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/CentreAlign3.png">


Now Highlight your text and on the drop-down in the toolbar select your new paragraph style.

Now you know how to create paragraph styles to align text, create two paragraph style for your client's address we created earlier to left align "E Company 1500 Sliver Valley" and right align "Los Angeles Av. CA 41741".

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/CentreAlign4.png">

If you find you text is squashed in a cell, double click the cell and press ctrl you will find a tool will appear if you click the edge of the cell that will allow you to change the size of the cell.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/CellSize.png">
<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/CellSize2.png">

We're nearly there! But the size of the rows aren't quite right, use the same method of clicking inside a cell and pressing ctrl to resize the cell height. You can press F6 and compare to the PDF until you find a height that looks correct and prints the same amount of call records per page as displayed on the PDF. Look at the size and position of all your flow areas and try to edit them to look as similar to the PDF as possible. 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/TableStyled.png">

The only issue is the headings are too close to the top of the table, we need to add space before the text. This can be done by creating a new paragraph style and apply it to our header text. In the 'General' tab of this style, under 'Space before on the first' select 'Yes'. Under 'Space before' I suggest 1mm, but you can try different styles and see what looks right to you.

The Date must be right aligned. The Date will need its own paragraph style to add a space before, align it right and also a 2mm 'Right indent' so it is not too far right to be touching the 'Call Time Beginning' cell. This can be done on the 'General' tab of the Layout Properties.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/1mmBefore.png">

If you press F6 to proof the document you will see the repeated variables for 'Date' are now not inline. 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/DateNotInLine.png">

Create a final paragraph style, right aligned with a 2mm right indent. 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/DateInLine.png">

## Further Pages

Phew! You've now created your 'Calls' page with an overflow page. If you look at the PDF you will see this letter can have 3 different variants:

1) Calls only
2) Internet and calls
3) Internet only. 

The PDF shows that when the recipient has internet only the first page of the internet displays the recipient and sender's address. Whereas when they have calls _and_ internet the first page of the internet bill has a layout is very similar to the call overflow layout.

So we need 5 pages
1) A call page
2) A call overflow page

**We did 1 and 2 together**

3) A first page for the internet for users that subscribe to both calls and internet (this will also be its own overflow page)

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/CallsAndInternet.png">

4) A first page for users that only subscribe to the internet

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/InternetOnly.png">

5) An overflow page for users that only subscribe to the internet

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/InternetOnlyOverflow.png">


Make these final three pages yourself using the same methods we used to make the first two pages. Name these pages; CallsAndInternet, Internet1, InternetOverflow respectively.

Remember to use the overflow tool so that the pages overflow correctly.

**Hint: CallsAndInternet will overflow to itself, just double click the overflow tool on the table **


## Data Transformer

If you press F6 to proof the document you may note that the table for 'Calls' displays for everyone, even Sandra Wilkinson who subscribes to internet only and has no need for a 'calls' page in her letter.

We need a way to tell the layout who needs which letter, so people don't receive letters with a heading and an empty table for a service they don't use.

For this we need the DataTransformer. This is a module that allows us to edit pre-existing data, for example later we will be editing the date format. But for now we will be using it to script new variables for the data.

**Note: if the positioning of your flow areas/table doesn't look quite right, don't worry, I'll go over some tips and tricks at the end of this document to tidy it up.**



Go back onto your main workflow and in the modules find the DataTransformer and connect it between the data input and the Layout (you will need to right click on the connection between the DataInput and Layout and select 'Disconnect').

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/DataTransformer.png">

Double click on the data transformer and we can see all our variables 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/DataTransformerProperties.png">

In the bottom right of the data transformer you will see a 'Creates an unlinked field' button. An unlinked field does not inherit any content and can be used to add new values to the records being read through this module.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/UnlinkedField.png">

Click this button and select 'string' on the drop-down that will pop-up. Name your new field 'CallsOnly'. This field will be used to tell the layout that when this variable is true the person that the bill is being sent to is only being billed for calls (rather than internet or internet and calls). 

Make sure it looks like this with the new field in line with the ID variable: 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/DataTransformerPropertiesCorrected.png">

and not like this with the new field 'CallsOnly' above the ID variable

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/DataTransformerPropertiesWrong.png">

For this new variable under the 'Field Converter' drop-down select script. We will script some code that will tell the layout if the recipient of the letter subscribes to calls only. 

Under the default column click the '...' button

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/....png">

For the 'Output type' select 'bool'. This means the output of the script will always be either 'true' or 'false'.

For the script paste in:

```
if(InternetConnectionsTotal.isEmpty() and not CallsTotal.isEmpty())
   {
   return true;
   }
else
   {
      return false;
   }
```

This script looks at the variable InternetConnectionsTotal, this is a variable we were given with the data in DataInput. It gives us the number of records for each internet connection. If this variable doesn't contain any records (is empty) and Calls total is not empty this variable will output 'true' otherwise output 'false'. 

This means:

* If there are no internet connection records and there does exist call records the variable 'CallsOnly' will return true
* Any other scenario means 'CallsOnly' will return false.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/CallsOnly.png">

Looking at this code try and create two more variables. 'CallsAndInternet' and 'InternetOnly' inside the DataTransformer. Don't worry if you're not sure, just look ahead and use the code in the document.

**Note: there are several ways to write this code, if yours doesn't match mine it doesn't mean it isn't correct.**



CallsAndInternet:

```
if(not (InternetConnectionsTotal.isEmpty()) and CallsTotal.isEmpty() )
   {
   return true;
   }
else
   {
      return false;
   }
```

InternetOnly: 

```
if(not (InternetConnectionsTotal.isEmpty()) and CallsTotal.isEmpty() )
   {
   return true;
   }
else
   {
      return false;
   }
```




## Page Logic

Great! But the layout still doesn't know when to display which letters. 

In the Layout Tree select 'Pages' and on the 'General' tab for 'Page order' you will see it is simple, this means the pages will display in the order they are created. For this drop-down select 'Variable selection'. Click the 'creates new page condition' button in the bottom right corner of Layout Properties. We need to create three new conditions as well as the default.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/PageOrder.png">

This allows us to choose variables and when these variables are met we can select which page that would direct us to. 

For the first variable - the order doesn't matter - select 'CallsOnly'. If a recipient only receives bills for calls the first page of their letter should be 'Calls1'. So select this under the 'Page' drop-down.

For the second variable select 'CallsAndInternet'. You will note of the PDF that recipients that are billed for calls and internet always see their calls bill first. Therefore under the pages drop-down you should select 'Calls1' again.

The third variable should be 'InternetOnly'. For users with internet only the first page they should see is 'Internet1', so select this under the 'Page' drop-down.

This should cover every scenario we would meet, but in case we are given data that doesn't match any of these variables for the 'Default' select 'Empty'. This means if there is any wrong data it won't print any bizarre letters.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/PageOrderComplete.png">


### Next Page 

We still need to tell the layout when they should overflow to the overflow pages we made. 

Select the 'Calls1' page, and in its Layout Properties go to the 'Next Page' tab. 

And under 'Type' choose 'Select by condition'.

There are three possible conditions, the recipient either:
1) Has too many calls and needs the page to over flow to the CallsOverflow page
2) The page doesn't need to overflow, but they also have internet, so the next page needs to be Internet1
3) Have no more pages and this is the final page

Therefore we need 3 variables for the 'Next Page' tab. There should already be a default variable, select the 'Creates a page condition' button to create 2 more.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/NextPage.png">

The default should be empty, so if conditions 1 and 2 aren't met, it will default to condition 3.

The conditions are always evaluated from the top to the bottom. Always check the sequence and if necessary use the arrow icons to modify it according to your needs. 

For the first variable select the condition 'Overflow', this needs to be the first condition to be evaluated because if a page overflows then the next page _must_ be the overflow page.  Select 'CallsOverflow' for the 'Page' drop-down. 

For the second new variable select 'CallsAndInternet' and set the page drop-down as 'CallsAndInternet'. 

This means if it is false that there is an overflow and true that the user has CallsAndInternet then the next page will be the CallsAndInternet. 

The final variable is the default which should be set to empty. This means that if there is neither an overflow, nor does the recipient have internet, there will be no next page.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/NextPageCompleted.png">

Now lets set the next pages for the CallsOverflow:

Similarly it needs 2 new variables created. 

The first variable must be checked for is the overflow. If there is an overflow, the CallsOverflow page must overflow to itself. 

The second variable must check if the recipient has CallsAndInternet, if they do the next page must be CallsAndInternet.

The final, default, variable needs to be empty if neither of these variables are met.

Try to do the remaining 3 pages yourself. If not don't worry, the answers are below...


**CallsAndInternet:**

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/OverflowCallsAndInternet.png">

**Internet1: **

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/OverflowInternet.png">

**InternetOverflow:**

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/OverflowInternetOverflow.png">

Great! You can press F6 and proof your letter. You now how a working letter! 

## Tiding up

Last step, lets look at ways to neaten up our letter and make sure all the pages look the same. 

If you press the select tool (the mouse icon in the top left of the screen) and select any of our flow areas you will see the position in the layout properties.

Firstly let's select the logo. You can see the X and Y position, its length and its width.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/Position.png">

* Make sure on every page the logo, recipient address, company address, and page count are in the exact same position and are the same size on every page.
* Make sure all the tables and headers on Calls1 and Internet1 have the same height, width and position.
* Make sure all the tables and headers on CallsOverflow, CallsAndInternet and InternetOverflow have the same height, width and position.



