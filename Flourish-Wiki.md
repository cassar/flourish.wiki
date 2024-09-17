Welcome to the flourish wiki!

## Clean Code

Along with the standard Rails convention, Flourish uses service classes to keep models and controllers smaller and centralise common tasks.

## Authentication

Devise is used to handle User authentication, and adding bespoke columns to the users table is avoided.

Business logic relating to authenticated users is encapsulated in the members table.

## Payments

All domain concepts relating to payments (fees etc) at the moment is done via PayPal. Therefore Contributions only represent those transfers made into the app's PayPal account.