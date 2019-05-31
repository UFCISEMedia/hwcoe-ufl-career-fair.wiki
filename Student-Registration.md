# Gather and Display Student Registrations
The [Participants Registered](https://github.com/UFCISEMedia/cise-cf-participants-registered) plugin creates a form for students to register on the website (displayed wherever you decide to put it), gathers those entries in a second area (Registration Entries), and, with the help of the shortcode [registration_table], displays a dynamic table of those registrations. 

## How-to
1. Ensure the Participants Registered plugin is installed.
2. Within the plugin, go to the _RequiredFiles folder and upload using the following order: **FIRST** upload "group_5cc1b7b8d4da2.json" to Advanced Custom Fields. **SECOND** upload "gravityforms-student-registration.json" to Gravity Forms.
3. Go to Forms > Student Registration > Edit. Click on Post Title. The default post status is draft, meaning you will need to approve each post before they are published live. This can be changed to another status if you wish. 
4. Go to the Student Registration Form Settings and update the dates/times to Schedule the form; Also update the Form Pending Message and Form Expired Message if necessary. 
5. Go to Confirmations and verify the confirmation message is what you'd like to use.
6. Go to Personal Data > Retention Policy. The default is to retain entries indefinitely, but you can change this if you'd like. You can also manually delete entries. _**NOTE:** This setting DOES NOT remove the entries from the "Registration Entries" tab._
7. Insert the form via the Add Form button within a page or post.
8. Insert the [registration_table] shortcode wherever you'd like to display the table of student registrants. 