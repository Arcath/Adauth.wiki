Adauth's UserModel provides a few useful methods which it uses in the generated sessions controller.

# Install

The [[User model generator]] creates an empty model for you with the migration for all the fields it needs. If you want to create this model manually or want to add this functionality to an existing model you first need to create a migration which adds these fields to your user model:

* login:string
* group_strings:string
* name:string
* ou_strings:string

To get the methods in your model you need to include the Adauth::UserModel module in your class. TO do this add 

     include Adauth::UserModel

below your class definition.

# Methods

## groups

This method turns `group_strings` into an array of groups.

## return_and_create_with_adauth

This method is used during the login process it takes an instance of Adauth::User for an input and then returns the corresponding user model for that user. It creates the user if it doesn't exist and updates all the attributes (so that group changes etc... are synced on login).

It works by calling `find_by_login` which is provided by ActiveRecord, if no user is found it calls `create_user_with_adauth` and adds it to the database. Once it has found a user (either by finding or creating) it calls `update_from_adauth` and then returns the user object.

## create_user_with_adauth

This method takes an instance of Adauth::User and then creates a matching user record for your application to use.

## update_from_adauth

This method takes an instance of Adauth::User and then updates the user's details to match.