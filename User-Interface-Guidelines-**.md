All code for all parts of KORA should be valid XHTML. When in doubt, check http://www.w3schools.com/html/html_xhtml.asp as a reference for guidelines on how to write code in a way which conforms to this standard. A few general coding themes:

* Whenever possible, use <div> tags around uniform blocks of code to allow for simple styling via CSS. Avoid static formatting tags whenever possible.
* Use <table class=”table”> for nicely formatted tables and <div class=”global_error”> for warnings or error messages
* Prefer use of <strong> to use of <b>
* Remember to properly close all tags. Thus, <br> becomes <br />, <img> becomes <img />, etc.
* Avoid displaying sensitive information such as database or query structure in error messages. Such information can be (and likely is) passed to system logs invisible to the user; any errors visible to the user should be clean and programmer-constructed rather than generic system messages.

Instructions to the user should be kept civil, clear, and concise. Avoid condescending, overly dramatic, or wordy tones in favor of simple, clear messages in the present or present imperative tense. Each (displayable) page should have a header displayed formatted as <h2>, and should include includes/header.php and includes/footer.php.