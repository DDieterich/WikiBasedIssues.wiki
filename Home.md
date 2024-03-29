Welcome to the WikiBasedIssues wiki!

### How to Add Date/Time Snippet to VSCode

1. Go to "Snippets: Configure User Snippets"
1. Select "markdown.json"
1. Add the following, replacing DDieterich with your name
   ```
   	"Add Date/Time": {
   		"prefix": "dtm",
   		"body": [
   			"$CURRENT_YEAR-$CURRENT_MONTH-$CURRENT_DATE $CURRENT_HOUR:$CURRENT_MINUTE:$CURRENT_SECOND $CURRENT_TIMEZONE_OFFSET  DDieterich  "
   		],
		"description": "Add a Date/Time Line Prefix for Issue Log"
   	}
   ```
1. On Windows, Use Ctl-Space to pup-up the Snippets, then select/type "dtm"

### Issues
* Submit New Issues to [WikiBasedIssues@DuaneDieterich.com](mailto:WikiBasedIssues@DuaneDieterich.com)
* [Issues Summary](Z-Issues-Summary)
* [New Issue Template](Z-Issue-Template)

**Note:** *GitHub Issues have been disabled.  Issues are now tracked in GitHub Wiki*
