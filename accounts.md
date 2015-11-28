# Accounts

A account object represents an account which keep track of financial transactions.
All accounts are arranged into hierarchical manner, as described below:

Example

> Account 100.01 - Available/Cash

> |Account|Level|Name|
> |-------|-----|----|
> |**1**_00_|Major 1|Assets|
> |**10**_0_|Major 2|Current Assets|
> |**100**|Major 3|Available|
> |01|Minor|Cash|

Additionally, each account can have a set of subaccounts for more detailed transaction.

Example

> Account 100.01.1 - Available/Cash - Head Office

## The account object

**Attributes**

|Field|Type|Description|
|---|---|---|
|id|_integer_|Account identification|
|name|_string_|Account name|
|notes|_string_|Detailed account description|
|inverted|_boolean_|Indicates an inverted behavior from expected from parent account|
|minors|_list_|A list of [minor](accounts#the-minor-account-object) accounts|

Example Response

~~~ json
{
	"id": 100,
	"name": "Available",
	"minors": []
}
~~~

## The minor account object

**Attributes**

|Field|Type|Description|
|---|---|---|
|id|_integer_|Account identification|
|name|_string_|Account name|
|notes|_string_|Detailed account description|
|inverted|_boolean_|Indicates an inverted behavior from expected from parent account|
|subs|_list_|A list of [subaccounts](accounts#the-subaccount-object)|

Example Response

~~~ json
{
	"id": 7,
	"name": "Accumulated Depreciation",
	"inverted": true,
	"subs": []
}
~~~

## The subaccount object

**Attributes**

|Field|Type|Description|
|---|---|---|
|id|_integer_|Account identification|
|name|_string_|Account name|
|notes|_string_|Detailed account description|

Example Response

~~~ json
{
	"_id": 1,
	"name": "Google for Work",
	"notes": "Includes e-mail, storage, calendar, docs etc"
}
~~~

## List all accounts

Returns a list of accounts.

**Arguments**

|Name|Type|Description|
|---|---|---|
|level|_integer_|Indicates which level should be retrieved|

**Definition**
~~~ http
GET https://api/v1/accounts
~~~

Example Request
~~~ bash
curl https://api/v1/accounts/?level=1 \
   -u BQokikJOvBiI2HlWgH4olfQ2:
~~~

Example Response
~~~ json
[
	{
		"id": 1,
		"name": "Assets"
	},
	{
		"id": 2,
		"name": "Liabilities and Stockholders' Equity"
	},
	{
		"id": 3,
		"name": "Expenses (Income Statement Accounts)"
	},
	{
		"id": 4,
		"name": "Revenues (Income Statement Accounts)"
	},
	{
		"id": 5,
		"name": "Results Calculation"
	}
]
~~~