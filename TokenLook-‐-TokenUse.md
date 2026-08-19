# Introduction

This directory inside the main repository contains source code files and configuration files, which will use the JWT tokens to perform mail related actions.

## The `main.py` file
* This is the main source file which calls multiple methods and functions which are implemented in the `tokenlook.py` file
* The file is intended for the command line interface of the tool, and currently takes no command line arguments

## The `tokenlook.py` file
* Source code implementing most API methods of the Outlook REST API.
* Also implements other misc functions used in the `main.py` file
* This file has reusable classes and functions, they will also be used in the `app.py`, which is the WebUI version of the tool

## The `app.py` file
* WebUI implementation of the TokenLook tool

## The `tokenlook_config.json` configuration file

* The example structure of the JSON configuration is below
```js
{
  "current_jwt": ["JWT-VALUE1", "JWT-VALUE2"],
  "data_dir": "local_data",
  "proxy": ["http://127.0.0.1:8080", "PROXY2", "PROX3"],
  "mail_numb": 10,
  "keyword_search": ["pass", "username", "credentials", "key"]
}
```

* `current_jwt` : specify single or multiple JWT token values, the token values could be for different user accounts
* `data_dir`: specify the directory path to which the tool will save emails extracted in JSON format, as well as attachments extracted on demand
* `proxy`: specify the proxy to tunnel traffic through, leave empty to avoid using any proxy. Useful for debugging traffic, by using proxies such as BurpSuite
* `mail_num`: specify the maximum number of emails to extract, minimum value requirement is 10. Note that the tool extracts the emails universally, without specifying any specific folder such as Inbox or DRAFT. The maximum number specified here will be extracted globally, combined from all folders.
* `keyword_search`: specify a list of words to search inside the extracted emails, useful for scenarios such as looking for clear text credentials inside email content


## Example execution
* When the tool is run for the first time, it will start with each JWT token present in the `current_jwt` list in the config file.
* For each JWT user context, the tool will extract the maximum number of emails specified by the `mail_numb` in the config file and then run the `Send-Email` --> `Key-Search` menus. 
* If there are multiple JWT user contexts the flow is repeated for each user context.
    * In a future update, we will add initial check, which will loop through all JWT tokens present in the list, provide user with option to select the user context to use and then it will run the remaining flow including `Send-Email` and `Key-Search` menu against that particular user context.
* For all the extracted email a local JSON copy is made, prefixed the message ID of the mail, if the email content type is HTML, the tool also saves the email as HTML file, for conveniently viewing it in browser.
* Below is an image showcasing the tool run with a single JWT user context present in the `current_jwt` list and proxy config specified as `http://127.0.0.1:8080`

<p align="center">
  <img src="https://raw.githubusercontent.com/vrikodar/TokenLook/refs/heads/main/Images/example_exec1.png" alt="Example execution 1">
</p>

* The image below showcases the scenario when the maximum number of emails have been extracted, the user is asked if the user wants to execute the `Send-Email` menu.
    * Selecting `Y/y` will open the `Send-Email` menu under the current JWT user context
    * Selecting `N/n` will automatically move to next JWT user context (`if available`) and start the specified maximum number of email extraction, and prompt for the `Send-Email` menu. This cycle continues for all the JWT contexts 

<p align="center">
  <img src="https://raw.githubusercontent.com/vrikodar/TokenLook/refs/heads/main/Images/example_exec2.png" alt="Example exec 2">
</p>




# The Send-Email menu

<p align="center">
  <img src="https://raw.githubusercontent.com/vrikodar/TokenLook/refs/heads/main/Images/send_mail_menu.png" alt="Send-Email Menu">
</p>

* Once the tool is finished extracting the maximum number of emails specified in the config file for all the JWT user contexts
* It will automatically run the `Send-Email` menu
* The `Send-Email` menu is what allows the user to perform various mail related action
* Currently the menu has `18` options out of which 16 are mail related activities

## `Send Email without attachment` - Menu option1

* This menu option lets the user send an email without attachment.
* **currently this option, only supports specifying one recipient at a time, in future we will update this feature to take a list of recipients or multiple recipients**
* When this menu option is selected by the user, It prompts the user to answer some questions, as shown in the image below
<p align="center">
  <img src="https://raw.githubusercontent.com/vrikodar/TokenLook/refs/heads/main/Images/send_mail_menu_opt1.png" alt="Send-Email Menu Opt1">
</p>

* The user is asked to input following:
    1.) The subject of the email to send
    2.) The content type to send
    3.) The content body to send (depending on the content type)
    4.) The recipient email
    5.) Choose, whether to save the email in JWT context user's sent mailbox or not (`True/False`), note that choosing False, will result in email not showing anywhere in the JWT user context (**The sent email will basically be invisible to the JWT context user in their outlook app**).

* For the 2nd option `Content Type` the tool operator can either select `Text` or `HTML`
* Selecting `Text`, prompts the tool operator to type in the email, only when the operator enters `end-of-body` and presses enter, the content body is considered finished.
* Selecting `HTML` prompts the operator to type in the PATH of the HTML file to be sent as email content, good for internal phishing emails and scenarios such as, trying to make your emails look like legitimate document shares on "SharePoint" 
* The images below show, the tool operator selecting content type as `HTML` and HTML email content based email delivered to a test mailbox
* Note that the `test.html` file was in the same directory, hence only the file name is specified
<p align="center">
  <img src="https://raw.githubusercontent.com/vrikodar/TokenLook/refs/heads/main/Images/send_mail_menu_opt1_html.png" alt="Send-Email opt1 HTML">
  <img src="https://raw.githubusercontent.com/vrikodar/TokenLook/refs/heads/main/Images/send_mail_menu_opt1_html2.png" alt="Send-Email opt1 HTML recv">
</p>


## `Send Email with attachment` - Menu option2

* This menu option lets the tool operator send an email with attachment.
* Selecting this option prompts the operator to enter relevant details such as the target email, attachment path etc.
* Below is an example run using this option.
* The tool give the operator an option to choose a different file name than the original filename for the attachment.  

<p align="center">
  <img src="https://raw.githubusercontent.com/vrikodar/TokenLook/refs/heads/main/Images/send-mail-attach1.png" alt="Send-Email attach 1">
  <img src="https://raw.githubusercontent.com/vrikodar/TokenLook/refs/heads/main/Images/send-mail-attach2.png" alt="Send-Email attach 2">
</p>


## `Reply to a message (standard single reply)` - Menu option3
* Selecting this menu option allows the operator to reply to a message.
* This is a standard single reply, similar to the "reply" option in standard Outlook app (Replies only to the From addresses in the email chain).
* To reply to an email message the operator will have to input the message ID of the mail message.
* The message ID can be found from the email JSON (value "Id") files saved on the disk.
* Below is an example run for replying to an email
<p align="center">
  <img src="https://raw.githubusercontent.com/vrikodar/TokenLook/refs/heads/main/Images/email_reply1.png" alt="Reply single">
</p>


## `Reply all to a message (reply all (same as mail app))` - Menu option4
* Similar to the "reply all" in outlook app, the operator can also do a "reply all".
* This menu option also requires the operator to input the message ID value 
<p align="center">
  <img src="https://raw.githubusercontent.com/vrikodar/TokenLook/refs/heads/main/Images/email_reply_all.png" alt="Reply all">
</p>

## `Create a draft message without attachment (saved to the Drafts folder)` - Menu option5
* This menu option allows the operator to create a DRAFT message in the JWT user's default DRAFT folder
* Note that this option doesn't allow adding attachments.
* Below is an example run of creating a DRAFT message

<p align="center">
  <img src="https://raw.githubusercontent.com/vrikodar/TokenLook/refs/heads/main/Images/draft_message_create.png" alt="DRAFT create">
</p>



## `Send a draft message` - Menu option6
* This menu option allows sending the mail messages which are currently in DRAFT
* The operator is required to input the message ID of the email currently in DRAFT state.
* Note that if you created the DRAFT in first place, the tool does print the ID of the created draft on screen. 
* The ID can also be found from the JSON file after running the extraction again, which will cause the DRAFT message to also be pulled and saved to disk
* Below is an example run of sending a DRAFT message

<p align="center">
  <img src="https://raw.githubusercontent.com/vrikodar/TokenLook/refs/heads/main/Images/draft_message_sent.png" alt="DRAFT sent">
</p>


## `Delete mail messages (Permanently Deleted)` - Menu option7
* This option allows the operator to delete mail messages from the JWT users global Mail-box
* Once selected, the tool will prompt the operator to input single or multiple message IDs separated by a comma ",".
* The respective message or messages are deleted one by one.
* Note that these messages are permanently deleted and will no longer be present in the JWT context user's Mail-box.
* Below is an example run of deleting two emails at once.

<p align="center">
  <img src="https://raw.githubusercontent.com/vrikodar/TokenLook/refs/heads/main/Images/delete_mail_messages.png" alt="delete messages">
</p>


## `Get current auto reply settings (view current auto reply settings)` - Menu option8
* Selecting this menu option will display the current auto reply settings configured for the JWT user context.
* Below is an example run, displaying the scheduled auto reply setting for the current JWT user context

<p align="center">
  <img src="https://raw.githubusercontent.com/vrikodar/TokenLook/refs/heads/main/Images/auto_reply_settings_display.png" alt="auto reply">
</p>



## `Schedule auto reply [e.g OOO]` - Menu option9
* The operator can also change the existing auto reply settings or enable new auto reply.
* Currently the tool only supports creating a scheduled auto reply.
   * In future release, the option to configure a permanent auto reply will be configured.
* When this menu option is selected, the tool prompts the operator to input start, end data as well as the message to send in auto reply.
* The start and end timestamps follow a specific format `YYYY-MM-DD-HH(hours in 24hr format)-MM(Minutes)`, it is recommended that the operator enter time according to the UTC converted hours equivalent to the desired timestamp specific to the timezone of choosing.
* Below is an example run of updating the auto reply settings, the update is also showcased in the teams account of the JWT user context.

<p align="center">
  <img src="https://raw.githubusercontent.com/vrikodar/TokenLook/refs/heads/main/Images/update_autoreply.png" alt="auto reply">
  <img src="https://raw.githubusercontent.com/vrikodar/TokenLook/refs/heads/main/Images/autoreply_in_teams.png" alt="auto reply">
</p>

## `Get email attachment(s)` - Menu option10
* This menu option allows the user to download attachments for single or multiple emails
* The program will prompt the operator to input email message ID(s), for multiple the IDs multiple values can be input. separated by space.
* Each message will be processed one by one.
* Looping through each message the tool will first scan available attachments in that message, and display the attachment name and its unique ID.
* The tool will then prompt the user to input the ID of attachment to download, for multiple attachments, multiple attachment IDs can be input separated by space.
* In example run below, from an email message a `sample.pdf` attachment is downloaded.
* Note that on disk these attachments are saved to the local data directory specific to the current JWT user context.
* In current case a unique directory specific to the current JWT user context is created inside `local_data`, emails extracted in JSON or HTML including attachments are saved to this directory
* **In case an attachment with same name is downloaded more than once, it gets overwritten** (**IMPORTANT THING TO KEEP IN MIND**)

<p align="center">
  <img src="https://raw.githubusercontent.com/vrikodar/TokenLook/refs/heads/main/Images/saved_to_disk_attachment.png" alt="auto reply">
</p>
 

## `Delete email attachment(s) (Permanently Deleted)` - Menu option11
* This option allows the operator to delete attachments from mail messages
* Note that this can delete attachments from any type of message (that is sent or DRAFTS etc.), however the attachments are deleted from the current JWT user's context. For example, for a sent message the deleted attachment will be gone from the current JWT user's Mailbox, but the attachment will still be available in the mailbox of receiving user.
* For the current JWT user context deleted attachments are permanently deleted, and can't be recovered.
* Below is an example run of deleting a PDF attachment from an email.

<p align="center">
  <img src="https://raw.githubusercontent.com/vrikodar/TokenLook/refs/heads/main/Images/delete_attachment.png" alt="auto reply">
</p>


# The Keyword Search menu
* The keyword search menu is a built in feature which allows searching through extracted emails for specific content.
* For example "Searching for keywords "password", "username" etc inside the the email contents. The keyword search menu can be used exactly for this purpose
* The keyword search menu has 3 simple options
    1. Search for keywords from config: will simply search each individual keyword mentioned in the "tokenlook_config.json" inside the "keyword_search" list
    2. Add additional keywords in search and perform the search: This option allows the operator to specify additional keywords to search, note that this option does not make changes to config file but will search for existing keywords in config along side the new user specified keywords
    3. clear console: clears the console screen   

## Keyword Search menu (`Basic view`)
![Keyword Search Menu - Basic Main view](https://raw.githubusercontent.com/vrikodar/TokenLook/refs/heads/main/Images/keyword_search_menu_first.png)

## Keyword Search: `Option 2 - Add additional keywords`
* Selecting this option allows the operator to specify additional keywords to search for
* The additional keywords to search can be put in input separated by space (if adding multiple). 
![](Keyword Search Menu Option 2)(https://raw.githubusercontent.com/vrikodar/TokenLook/refs/heads/main/Images/keyword_search_menu_option2.png)
