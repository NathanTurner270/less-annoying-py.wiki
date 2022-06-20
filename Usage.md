# Usage

## Importing

You can import the module form within your python script by putting:

```python
from LessAnnoyingPy.crm import LACRM
```

Here is an example of how to search for a single contact with the LACRM class after importing it.

```python
crm = LACRM(token_location="Your/Token/Location") # The location of your config.json (This will be explained in more detail later)
results = crm.search_contacts("Example Person")
```