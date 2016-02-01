Why?

Who likes filling out essentially the same form over, and over,... and over again?  It's one of my pet peeves.  I'm sitting in a doctors office, an office that I have visited before, and I'm asked to fill out paper work for one of my children because it is their first time.  We live at the same address and have the same phone number, the same emergency contacts.  Why not fill out that information for me first before handing me the paper work?  Better yet, why not allow me to fill out that information digitally and send it to the office ahead of time?

Even though digital media is everywhere in our lifestyle and economy, there are valid reasons why some still insist on maintaining paperwork.  Why not at least making the task of maintaining paperwork easier?

Every year I participate in a local scout troop's rechartering which involves paperwork for new members.  There is at least an electronic rechartering process that takes away most of the pencil-in-hand paper form-filling manual labor out of the mix, but as new boys come on board as well as parents and new leaders, there will still be paper work to deal with.  Some of those forms require you to fill out over 100 fields and press through 4 sheets of paper.  How nice would it be to prepopulate data ahead of time and hand over to applicants for final approval and signatures?  How nice would it be for leaders to apply their signature to those forms ahead of time?  That could really save many from a lot of cramped hands!

The nice thing about PDF documents is that they are widely used and accepted.  How many times have you shared a document file used by a popular word processor with someone only to hear them say that the document looks borked when they open.  When I want a document to look the same on my friends' computers, I render my document as a PDF document.

The other nice thing about PDF documents is that they have elements that are marked as fields and can be placed anywhere in the document (e.g., over the visual representation of a field that should be filled out).  We can place images in a PDF document as well, so adding an image of a signature is trivial.  So with some understanding of the PDF specification, some tools and some programming, a PDF form filler can be created.

Gathering requirements
----------------------

Someone has a PDF document and wants to create form fields in that PDF document and then provide data that can be used in a traditional "mail-merge" fashion to generate and print a collection of PDF documents.  We can create this using Ruby on Rails, providing a web interface that can be used to upload, manipulate and download PDF documents that can then be printed with their local PDF reader application.

We'll start simple; only one PDF document can be loaded at a time.  This should make programming a little simpler up front and also help keep data storage under control.

1. upload PDF document
2. backend will render PDF pages as images and then queue up those images to be paginated on the front end
3. images will be rendered in the web browser window; user can click arrows to navigate to different images
4. image depth should be low enough that shapes can be rendered on top, shapes that represent a form field
4. PDF page image and form fields should be confined to a canvas region
5. form fields can be added; meta data for these form fields should include dimensions(x, y, width, height), name, font size, font kerning; font family will be restricted to one whose characters are all the same width
6. form fields can be modified with mouse actions; click and drag to a given location; resize handles; each form field should have a solid border and an opaque fill
7. clicking on the properties icon (a gear?) should allow one to set the font size and character kerning; it would be nice if a preview of the text was given while the properties popup is active
8. each mouse action should send updates to the backend queue (e.g., Resque) and processed accordingly
9. a status light on the page should turn to red when there are update jobs in the queue and to green when the queue is empty, providing feedback to the user when their document is saved
10. a refresh page button can be provided, but will be disabled while there are update jobs in the queue
11. a control on the page should allow for images to be uploaded that can be included in the PDF document; these would typically be signatures; we could limit the size of these images to prevent abuse
12. uploaded signatures will be displayed to the right of the canvas; each uploaded signature can be clicked on and dragged into the canvas to place the image; 
13. meta data for signatures should include dimensions(x, y, width, height), name
14. multiple instances of a signature image can exist in the same PDF page
14. multiple instances of a form field can exist in the same PDF page; a value updated in one PDF form field will be reflected in all duplicates throughout the entire document (not just within a single page)
15. keeping things simple at this point, form field values will be provided in a JSON packet (either file uploaded or paste in a text area); for this version, the JSON packet will be flat (no heirarchy, just key/value pairs); heirarchical data representation can be addressed later
15. the JSON packet should represent an array of objects, each object representing the data for one version of the PDF document
16. with the form fields, signatures and data in place, click the generate button; if there is only a single object in the JSON array, a PDF document should be presented to the user
16. if there is more than one object in the JSON array, a zip archive of PDF documents should be presented
17. since in this first version of the PDF form filler we are not permanently storing session data, a button can be used to export form field and signature data locally to a file
18. a button can be used to import form field and signature data from a local file
19. the user can create a new session, upload their PDF document and data file and generate PDF documents from that
20. the name of the export file should use the name of the provided PDF file along with the `dat` suffix

Design
------

Start new session; upload PDF

![20160130-create-a-pdf-form-filler-005](https://cloud.githubusercontent.com/assets/218810/12698027/18622fb0-c747-11e5-89e3-7212b0c06c00.jpeg)

Start creating fields and signatures.  Create new field and click and drag to PDF image.  PDF document will need to remain at full res so that a translation can be made from the interface to actual PDF syntax. 

![20160130-create-a-pdf-form-filler-002](https://cloud.githubusercontent.com/assets/218810/12698025/184bfb78-c747-11e5-8461-ffd27bb161cd.jpeg)

Edit properties for a given form field; each time a property is changed, it is automatically updated.  From the field properties dialog, one can also remove a form field or clone it.

When field is selected, it's color is changed to so indicate.  

In addition to clicking on the cog to access properties and actions for the form field, one should be able to use many of the common key shortcuts to manipulate form field properites such as resizing and repositioning.

### Common Key Shortcuts

* Option Key + Mouse Click/Drag edge should use "mirroring".  As I move the right edge to the right, the left edge should move to the left at the same time, the anchor point being the horizontal midpoint of the form field.  Option Key + Mouse Click/Drag corner should resize the form field uniformly from all sides, again, anchored from the center.
* Shift Key + Mouse Click/Drag edge resizes the form field uniformly from all sides, anchored from the edge farthest from the drag handle.  Shift Key + Mouse Click/Drag corner should resize the form field uniformly from all sides, anchored from the most opposite corner.
* Mouse Click/Drag edge alone (without key modifiers) uniformly resizes the two perpendicular edges.  Mouse Click/Drag corner alone resizes all sides, but not uniformly.
* Cmd-C, Cmd-V should clone the form field; it should paste at the location of the mouse pointer.  The Delete key should remove the form field.  Cmd-Z should undo up to the last 5 actions.  Cmd-Shift-Z should redo up to the next 5 actions.
* Option Key + Mouse Click/Drag body should clone the form field.

![20160130-create-a-pdf-form-filler-003](https://cloud.githubusercontent.com/assets/218810/12698028/186537b4-c747-11e5-9453-0fa1b06fd1c3.jpeg)

Managing signatures should be similar to form field actions.

![20160130-create-a-pdf-form-filler-004](https://cloud.githubusercontent.com/assets/218810/12698029/1865bc7a-c747-11e5-8359-6a0f9bcf67df.jpeg)

Adding a new signature opens an additional dialog which is closed once submitted.

![20160130-create-a-pdf-form-filler-006](https://cloud.githubusercontent.com/assets/218810/12698026/18618fb0-c747-11e5-8493-d11fae942d68.jpeg)

Form Field and Signature Browsers
---------------------------------

![pdf-filler-screen-shots 001](https://cloud.githubusercontent.com/assets/218810/12698850/03086a06-c75d-11e5-8cc2-942bbec1ce97.jpeg)

![pdf-filler-screen-shots 003](https://cloud.githubusercontent.com/assets/218810/12698851/031e26c0-c75d-11e5-9e75-9fd62207d2e5.jpeg)

Interacting with the PDF Canvas
-------------------------------

A user may Mouse Click/Drag in some region on the canvas where there is not already a form field or signature to define a new form field.  If Mouse Click by itself will create a form field with the default width and height values at the position of the initial mouse click.

Once the mouse is released, the properties dialog for the new form field should open close to where the mouse release event took place.  Also, the form field or signature element should be highlighted to indicate it is the target for the properties being edited.

A Mouse Click/Drag on an existing form field or signature will move the element to another location.  Canvas block elements can overlap one another, although doing so may make it more difficult to interact with (due to one being underneath the other).

A Shift + Mouse Click/Drag can be used to select multiple canvas elements.  From there, Mouse Click/Drag on one of the selected canvas elements will move all selected canvas elements at the same time, retaining the positions between each.

A Shift + Mouse Click/Release can be used to select/deselect multiple canvas elements one at a time.

A Shift + Mouse Click/Drag will deselect any canvas elements that were already selected prior to the initial mouse click while at the same time selecting canvas elements that were not already selected.

See also "Common Key Shortcuts"

Types of Available Canvas Elements
----------------------------------

1. text field (font size determined from height of element; kerning determined once maxlength is defined)
2. text area (free form; include line spacing)
3. circle checkboxes (true, false, undefined)
4. signatures (images, really; probably want to use an image with a transparent background)

Data Persistence
----------------

In this version, we will allow one PDF document to be saved (up to 25 pages, standard 8.5x11) for each registered user.  Authentication will be done via standard username/password (I'd like to expand that to Oauth2 with Facebook and Google+); new accounts will need to be confirmed.

A PdfDocument has many pages and has one form field data record.  The form field data record is a JSON array serialized as a string. [Yajl Ffi](https://github.com/dgraham/yajl-ffi) will be used before generating the pdfs to parse object graphs for each JSON record.  The keys should match identically the names of the canvas elements which will pull the values directly from the in-memory object graph specified by the desired array index.

The same form field model can be referenced througout the pdf document using different canvas elements linked to the same form field.

![pdf-filler-screen-shots 001](https://cloud.githubusercontent.com/assets/218810/12720305/fec4128a-c8ae-11e5-8301-1703d3f0774d.jpeg)

When a user creates a new pdf document, a record will be created and associated with the user.  A job will fire off to export each page from the pdf document as an image; use imagemagick to accomplish this.  Create and store a page record for each image.  Each page is associated with many canvas elements, each being either a form field or a signature.  Use [Cloudinary](http://cloudinary.com/) to store image files and [Carrierwave](https://github.com/carrierwaveuploader/carrierwave) to access images (pdf pages and signatures).

To perform the task of filling in the pdf form fields, use [PDFtk](https://www.pdflabs.com/docs/pdftk-cli-examples/).  If you are hosting on [Heroku](https://www.heroku.com/), you will need to either [creating your own build-back for PDFtk](https://discussion.heroku.com/t/including-pdftk-in-my-buildpack/665/2) or using [Millie's precompiled pdftk](http://stackoverflow.com/questions/13545937/how-to-add-pdftk-to-heroku-cedar-app).  The PDFtk tool will be used when generating pdfs.  Pdf documents will be generated from the original pdf, *not the images*.
