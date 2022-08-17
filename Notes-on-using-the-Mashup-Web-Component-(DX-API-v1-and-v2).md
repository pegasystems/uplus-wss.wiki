# Introduction
Uplus provides the ability to show cases through different technologies including Pega Web Mashup and the Pega Embed UI (on Cosmos React).
The other option available is using directly the DX API v1 and v2 using the Web Mashup component also available on github - see [https://github.com/pegasystems/mashup-webcomponent](https://github.com/pegasystems/mashup-webcomponent)

This document presents some details on how to use this component
# Using action 'Display'

The display action allows to show a Harness when using Pega Web Mashup or a View Page using Pega Embed UI.
In the case of the mashupweb component, 3 types of display are supported:
- worklist
- tasklist
- dataview

the Worklist renders a table of assignments for the user and shows the case label, ID and priority - It is possible to change the title of the worklist

the tasklist is similar to the worklist in terms of data but renders the assignments as a flat list without using a table - it is more targeted for consumers

the dataView allows to show any Data page and render the data in a tabular format - to configure the dataView, using the extra parameter field and instead of using a key value format, enter directly the following JSON object

{"name":"D_pyUserWorkList","noresults": "No result found","params": [ { "name": "ID", "value": "wssuser2"}], "fields": [ { "name": "pxRefObjectInsName", "label": "ID"},
{ "name": "pxCreateDateTime", "label": "Create date", "type": "date"},
 { "name": "pyInstructions", "label": "Instructions"},
{"name": "pzInsKey", "label": "", "action": "Open"}]}

- name is the name of the DP - note that the DP must be available and marked as an API to be accessible
- noresults - text to show if no data found
- params - array of objects to pass as parameter to the DP
- fields - array of objects to show the columns in the table - the table is rendered in the order of this array - each field is indicated by a name (propertyname), a label (show in the heading of the table) - if the property name is called 'pzInsKey', automatically a button will be rendered instead of the key - the button caption will be set using the 'action' prop - clicking on the button will open the assignment


Note: if the params needs to be more dynamic and pass the user that is logged in, set the value of the parameters to '##USERID''. in this case, the Pega UserID that is currently logged in will be passed as parameter

# Setting the label for the attachment component

When using the pxAttachment component, the button label is not sent by the DX API 
![image](https://user-images.githubusercontent.com/29442140/185116964-da3ff6f9-e78b-44b9-891d-df289450eac2.png)

To set the label of the button when using the DX API v1 mashup web component, set the attribute 'LABEL' as custom DX attribute
![image](https://user-images.githubusercontent.com/29442140/185117025-b437c186-5e99-4155-8b04-90b5e49beb42.png)

