# API Reference

This page will show you how to use the LessAnnoyingPy module.

##  LACRM Class
This class is the main connection between python and the LACRM API.

### Parameters:

#### token_location | optional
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

#### url | optional
the API endpoint for LACRM. There is never a need to change this. 

*NOTE: Both of these tokens can be found [here](https://account.lessannoyingcrm.com/app/Settings/Api)*

-----

### Methods:

#### create_contact()
The CreateContact function is used to add a new contact or company to your CRM. You should probably familiarize yourself with the [difference between contacts and companies](https://www.lessannoyingcrm.com/help/difference-between-companies-and-contacts) before using this function, because it might make a little more sense that way.

##### Parameters:

###### contact | required
Contact object containing all the needed information to pass to the crm API. This uses the Contact class. Further documentation on this class can be found in the Contact section of this Wiki

-----

#### get_contact()
The GetContact function is used to retrieve a contact's information.

##### Parameters:

###### ContactId | required
This is the Id of the contact. If you added the contact via the API, you'll already have the Id. If you're using a contact that you entered from the CRM, [this page](https://help.lessannoyingcrm.com/help/getting-started-with-the-api#findingid) explains how to find the Id.

‍*Note: ContactId should be treated like a string, NOT an integer or any other number type.*

-----

#### edit_contact()
The EditContact function is used to edit an existing contact.

##### Parameters:

###### contact | required
Contact object containing all the needed information to pass to the crm API. This uses the Contact class. Further documentation on this class can be found in the Contact section of this Wiki

All other fields are the same as the [CreateContact ](https://www.lessannoyingcrm.com/help/createcontact-function-definition)function. Note that for the most part, we will only edit the fields you pass us, so you must pass a blank value to clear a field out. The only exception is the ContactName field where if you pass any part of the contact name, we'll update the whole thing (so don't just pass us a middle name, pass the first and last names too) and the custom fields which are all treated as one field, so you must pass in the entire array each time.

-----

#### delete_contact()
The DeleteContact function is used to remove contacts from your CRM.

##### Parameters:

###### ContactId | required
The Id of a the contact you want to delete. [Here are instructions for finding the correct ContactId](https://help.lessannoyingcrm.com/help/getting-started-with-the-api#findingid).

‍*Note: ContactId should be treated like a string, NOT an integer or any other number type.*

-----

#### search_contacts()
The SearchContacts function is used to retrieve a list of contacts and companies that match a

If successful, this function will return an array with a list of matching contacts and companies.

##### Parameters:

###### SearchTerms | required
The terms you want to search for (contact name, email, phone, etc.). This will search all fields for all contacts and companies in your CRM. If you want to return a list of all contacts and companies without a search filter, pass an empty string.

*Note: If you want to search for contacts in a specific group, you can do that by entering "Group:GROUP_NAME" as a Search term. GROUP_NAME is the name of the group with spaces replaced by underscores.*

###### NumRows | optional
The maximum number of rows you want returned. Can be between 1 and 500.

###### Page | optional
Use this if your results are limited by the number of Rows. For example, if your first search is capped at NumRows, you can then run a second search with Page = 2, and then another with Page = 3 in order to retrieve even more results.

###### Sort | optional
The field you'd like to sort the results by. Can be FirstName, LastName, DateEntered, DateEdited, or Relevance (which uses an algorithm to guess which contacts you want to see most based on your search keywords, and the last time you edited the contact).

###### RecordType | optional
By default, contacts and companies will be returned by this function. You can pass "Contacts" or "Companies" into this function if you want to filter to only get one record type or the other. Note: this is case sensitive, so "contacts" would not work.

-----