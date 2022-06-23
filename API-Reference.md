# LACRM Class
This class is the main connection between python and the LACRM API.

## Parameters:

###### token_location | str optional
file location of the .json to be used to hold important data that should not be in the code.
The structure of the .json is as follows: 
```json
{
  "crm-tokens": {
    "api-token": "AsdfDS5...",
    "user-token": "123D..."
  }
}
```

###### url | str optional
the API endpoint for LACRM. There is never a need to change this. 

*NOTE: Both of these tokens can be found [here](https://account.lessannoyingcrm.com/app/Settings/Api)*

-----

## Methods:

### create_contact()
The CreateContact function is used to add a new contact or company to your CRM. You should probably familiarize yourself with the [difference between contacts and companies](https://www.lessannoyingcrm.com/help/difference-between-companies-and-contacts) before using this function, because it might make a little more sense that way.

#### Parameters:

###### contact | Contact required
Contact object containing all the needed information to pass to the crm API. This uses the Contact class. Further documentation on this class can be found in the Contact section of this Wiki

-----

### get_contact()
The GetContact function is used to retrieve a contact's information.

#### Parameters:

###### ContactId | str required
This is the Id of the contact. If you added the contact via the API, you'll already have the Id. If you're using a contact that you entered from the CRM, [this page](https://help.lessannoyingcrm.com/help/getting-started-with-the-api#findingid) explains how to find the Id.

‍*Note: ContactId should be treated like a string, NOT an integer or any other number type.*

-----

### edit_contact()
The EditContact function is used to edit an existing contact.

#### Parameters:

###### contact | Contact required
Contact object containing all the needed information to pass to the crm API. This uses the Contact class. Further documentation on this class can be found in the Contact section of this Wiki

All other fields are the same as the [CreateContact ](https://www.lessannoyingcrm.com/help/createcontact-function-definition)function. Note that for the most part, we will only edit the fields you pass us, so you must pass a blank value to clear a field out. The only exception is the ContactName field where if you pass any part of the contact name, we'll update the whole thing (so don't just pass us a middle name, pass the first and last names too) and the custom fields which are all treated as one field, so you must pass in the entire array each time.

-----

### delete_contact()
The DeleteContact function is used to remove contacts from your CRM.

#### Parameters:

###### ContactId | str required
The Id of a the contact you want to delete. [Here are instructions for finding the correct ContactId](https://help.lessannoyingcrm.com/help/getting-started-with-the-api#findingid).

‍*Note: ContactId should be treated like a string, NOT an integer or any other number type.*

-----

### search_contacts()
The SearchContacts function is used to retrieve a list of contacts and companies that match a

If successful, this function will return an array with a list of matching contacts and companies.

#### Parameters:

###### SearchTerms | str required
The terms you want to search for (contact name, email, phone, etc.). This will search all fields for all contacts and companies in your CRM. If you want to return a list of all contacts and companies without a search filter, pass an empty string.

*Note: If you want to search for contacts in a specific group, you can do that by entering "Group:GROUP_NAME" as a Search term. GROUP_NAME is the name of the group with spaces replaced by underscores.*

###### NumRows | int optional
The maximum number of rows you want returned. Can be between 1 and 500.

###### Page | int optional
Use this if your results are limited by the number of Rows. For example, if your first search is capped at NumRows, you can then run a second search with Page = 2, and then another with Page = 3 in order to retrieve even more results.

###### Sort | str optional
The field you'd like to sort the results by. Can be FirstName, LastName, DateEntered, DateEdited, or Relevance (which uses an algorithm to guess which contacts you want to see most based on your search keywords, and the last time you edited the contact).

###### RecordType | str optional
By default, contacts and companies will be returned by this function. You can pass "Contacts" or "Companies" into this function if you want to filter to only get one record type or the other. Note: this is case sensitive, so "contacts" would not work.

-----

### create_note()
The CreateNote function is used to add a note to a contact's history.

#### Parameters:

###### ContactId | str required
This is the Id of the contact. If you added the contact via the API, you'll already have the Id. If you're using a contact that you entered from the CRM, [this page](https://help.lessannoyingcrm.com/help/getting-started-with-the-api#findingid) explains how to find the Id. 

*Note: ContactId should be treated like a string, NOT an integer or any other number type.*

###### Note | str required
This is the text that should appear in the note field.

-----

### create_task()
The CreateTask function is used to add a task in your CRM. You can optionally attach tasks to contacts and assign them to other users.

#### Parameters:

###### DueDate | str required
The date the task is due. If you enter it in the past, it will show up as an overdue task. The format should be YYYY-MM-DD

###### Name | str required
The name of the task. This is generally something like "Follow up with John Doe."

###### Description | str optional
Any additional information related to this task.

###### ContactId | str optional
Optional. The Id of a the contact this task is related to. [Here are instructions for finding the correct ContactId](https://help.lessannoyingcrm.com/help/getting-started-with-the-api#findingid). 

*Note: ContactId should be treated like a string, NOT an integer or any other number type.*

###### AssignedTo | int optional
Optional. If you want to assign this task to another user, pass their UserId using this parameter. [Here are instructions for finding the correct UserId](https://help.lessannoyingcrm.com/help/getting-started-with-the-api#findingid).

-----

### create_event()
The CreateEvent function is used to add an event to your calendar. You can optionally attach contacts and other users to the event if you want.

#### Parameters:

###### Date | str required
The date of the event. The format should be YYYY-MM-DD

###### StartTime | str required
The start time of the event. The format should be hh:mm (24 hour format). Enter this in the local time based on the timezone set in your CRM account.

###### EndTime | str required
The end time of the event. The format should be hh:mm (24 hour format). Enter this in the local time based on the timezone set in your CRM account.

###### Name | str required
The name of the event.

###### Description | str optional
A text field for entering any other details about the event.

###### Contacts | list optional
Optional. An array with the Ids of the contacts you want to attach to the event. [Here are instructions for finding the correct ContactId](https://help.lessannoyingcrm.com/help/getting-started-with-the-api#findingid).

The structure of this array is as follows:
```python
contacts = [1111, 2222, 3333, ...]
```

###### Users | list optional
And array with the Ids of the users that are attending the event. If you leave this parameter out, it will automatically be assigned to you. If you use this parameter, the event will only be assigned to you if you include your own Id in the array. [Here are instructions for finding the correct UserId](https://help.lessannoyingcrm.com/help/getting-started-with-the-api#findingid).

The structure of this array is as follows:
```python
users = [1111, 2222, 3333, ...]
```
-----

### add_contact_to_group()
The AddContactToGroup function is used to add a contact to one of the [groups](https://www.lessannoyingcrm.com/help/addcontacttogroup-function-definition#) in your CRM. Before calling this function, make sure you have already created the group.

### Parameters:

###### ContactId | str required
The Id of the contact that should be added to the group.

*Note: ContactId should be treated like a string, NOT an integer or any other number type.*

###### GroupName | str required
The name of the group. NOTE: If there are any spaces in the group name, you must replace them with underscores (_).

-----

### create_pipeline()
The CreatePipeline function is used to attach a new pipeline to a contact or company in your CRM.

If successful, this function will return an array with a PipelineItemId.

#### Parameters:

###### ContactId | str required
The Id of the contact or company you want to attach this pipeline to.

*Note: ContactId should be treated like a string, NOT an integer or any other number type.*

###### PipelineId | str required
The Id of the pipeline type you want to create. [Here are instructions for finding the correct PipelineId.](https://help.lessannoyingcrm.com/help/getting-started-with-the-api#findingid)

*Note: PipelineId should be treated like a string, NOT an integer or any other number type.*

###### StatusId | str required
The Id of the status for this pipeline. [Here are instructions for finding the correct StatusId](https://help.lessannoyingcrm.com/help/getting-started-with-the-api#findingid).

*Note: StatusId should be treated like a string, NOT an integer or any other number type.*

###### Note | str optional
A note to include with the first update.

###### Priority | int optional
Priority can be 1 (low), 2 (medium), or 3 (high)

###### CustomFields | dict optional
You can save information to any custom pipeline fields you've created. 

The structure of this dictionary is as follows
```python
{
    'CustomFields': {
        'FieldId': 'Example Test',
        'AnotherFieldId': 'Different example',
        ...
    }
}
```

-----

### get_pipeline_items()
The GetPipelineItemsAttachedToContact function is used to retrieve a list of all pipeline items that have been attached to a contact. For example, if you have a "Lead" pipeline and you attach a lead to a contact, this function will return the info associated with that lead.

If successful, this function will return an array of pipeline items. Each pipeline item will contain information about that specific item include the PipelineId (e.g. the Id corresponding to the "Lead" pipeline), the PipelineItemId (e.g. the Id corresponding to this particular lead) and information about the pipeline item such as the status and custom field values.

#### Parameters:

###### ContactId | str required
The Id of the contact you want to retrieve the pipeline items for.

-----

### update_pipeline_items()
The UpdatePipelineItem function is used to edit an existing pipeline item in the CRM.

If successful, this function will return an array that confirms the call was made successfully ("success" = "true").

#### Parameters:

###### PipelineItemId | str required
The Id of the pipeline item you want to update (this is returned after you call CreatePipeline, or you can get it from the GetPipelineReport function).

*Note: PipelineItemId should be treated like a string, NOT an integer or any other number type.*

###### StatusId | str required
The Id of the status for this pipeline. [Here are instructions for finding the correct StatusId](https://help.lessannoyingcrm.com/help/getting-started-with-the-api#findingid).

*Note: StatusId should be treated like a string, NOT an integer or any other number type.*

###### Note | str optional
A note to include with the first update

###### Priority | int optional
Priority can be 1 (low), 2 (medium), or 3 (high)

###### CustomFields | dict optional
You can save information to any custom pipeline fields you've created. NOTE: we will only update the custom fields that you pass us in this array. For example, if you have two custom fields defined but you only pass us one, we'll update that field and leave the other one alone.

The structure of this dictionary is as follows
```python
{
    'CustomFields': {
        'FieldId': 'Example Test',
        'AnotherFieldId': 'Different example',
        ...
    }
}
```

-----

### get_pipeline_report()
As the name suggests, the GetPipelineReport function is used to retrieve the data from a pipeline report. It will include the contact and pipeline data for any contacts/companies in the pipeline.

If successful, this function will return an array with a list of contacts and their pipeline information (or an empty array if there are no results that match your parameters).

#### Parameters:

###### PipelineId | str required
The unique identifier of the pipeline you want to retrieve. You can get a list of your PipelineIds [here](https://www.lessannoyingcrm.com/app/settings/api).

*Note: PipelineId should be treated like a string, NOT an integer or any other number type.*

###### SortBy | str required
The field you'd like to sort the results by. Can be Priority, DateNote (the date of the last pipeline update), ContactName, or Status.

###### NumRows | int optional
The number of records returned. The default is 100, but you can set it to any number between 1 and 500. Note that if a contact has more than one pipeline attached to them, they might appear more than once.

###### Page | int optional
Use this if your results are limited by the number of Rows. For example, if your first search is capped at NumRows, you can then run a second search with Page = 2, and then another with Page = 3 in order to retrieve even more results.

###### SortDirection | str optional
Can be ASC to sort from low to high or DESC to sort from high to low. Defaults to ASC.

###### UserFilter | str optional
Defaults to show all records the API user has access to, but you can pass in a specific UserId to only show contacts assigned to that user. [Here are instructions for finding the UserId](https://help.lessannoyingcrm.com/help/getting-started-with-the-api#findingid).

###### StatusFilter | str optional
Set which statuses to return. By default, only open statuses will be returned but you can set this to "all" to show all statuses (open and closed), "closed" to only show closed statuses, or pass a specific StatusId to only show that particular status. You can get a list of your StatusIds [here](https://www.lessannoyingcrm.com/app/settings/api).

-----

### get_pipeline_settings()
The GetPipelineSettings function will return a list of all of your pipelines along with each pipeline's ID and a list of statuses. This can be helpful for retrieving pipeline and status IDs so that you can attach pipeline items to your contacts via the API.

*Note: This function does not return individual pipeline items (e.g. a list of your leads). It returns the pipeline categories themselves (e.g. if you have a lead pipeline, a trouble ticket pipeline, and an invoices pipeline, this will return three results)*

-----

### get_user_info()
The GetUserInfo function is used to retrieve meta information about your CRM account.

-----

### get_custom_fields()
The GetCustomFields function is used to retrieve a list of all the custom contact/company fields you've created in your CRM.

-----