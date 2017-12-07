## Milestones
1. Functional prototype of the inventory tracking web application
2. Update look and feel as needed
3. Add basic reporting features

## Requirements Summary
This app should have views that will display all of the records in a table or multi-table view and forms that will display one record in a table or multi-table view (i.e. to perform CRUD operations).  Multiple-record views that are based on two or more tables should initially display records in the table that is at the top level of the DB hierarchy in comparison to the other tables in that view.  Clicking on one of these records should display that record's child records.  Ideally, multiple-record views should be printable, sortable, searchable, filterable and exportable (to a .csv-format file).  Single-record views should be printable and exportable.  "Reports" can be multiple-record views that are printable, sortable, and exportable.  If those views can have headings, then, for all intents and purposes, they are reports.

The .zip file also includes a proposed graphic for the menu page.  The file is named Watermark_for_menu_page.jpg.  Also included in the .zip file is the MS Word version of the graphic and the original photo in a file named "Pic_for_logo.jpg".

Item Number, Department, Location, SupplierID and Item Units play a role as lookup fields. They have their own tables. Any time these fields appear in a form, they should be formatted as combo boxes (i.e. drop-down fields). If these encoded fields have descriptions, they should be displayed in the drop-down list and, optionally, displayed in a read-only field in a form right next to the code.

I do not want just anyone to be able to see the information in this DB.  Therefore, including a login module is a requirement.  Ideally, though, I'd like the app to log the user in via the certificate on the user's Smart Card.  Have you written such a module?  There seems to be plenty of information on the web about how to do this.  Obviously, the DB would have to include a table of valid users to compare to the user identity info read from the Smart Card certificate.  I believe that the existing app also has info about each user's role (aka level of access) in the table, but I have to check this.

## Additional requirements
Please see the [completed issues](https://github.com/jbyall/sis-poc/issues?q=is%3Aissue+is%3Aclosed) for more documentation on requirements/specs that were added or changed during the development process.