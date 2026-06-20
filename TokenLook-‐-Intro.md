# Introduction
TokenLook is a complete toolkit which can be used for extraction of JWT tokens from outlook process memory as well as using those tokens to perform all outlook mail related operations, such as sending emails, deleting emails, creating drafts, downloading attachments.

# Command Line and WebUI
The toolkit comes in a command line interface as well as a GUI interface. The GUI interface is currently under active development and more features are being added to it with time.

## Various Directories inside the main repository and what each means?

### Directory - `TokenExtract`
Contains POC scripts and details around extracting the tokens from Outlook app process memory.

### Directory - `TokenSRV`
Contains POC scripts and details around building a robust infrastructure around ex-filtration of the tokens extracted from the Outlook process memory

### Directory - `TokenUse`
Contains POC scripts and details around using the extracted tokens to perform mail related actions such as extracting emails, sending emails, deleting emails, downloading attachments etc.
