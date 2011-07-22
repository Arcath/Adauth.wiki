The user model generator creates a user model and the migration to create its table. The model includes all the methods from Adauth::UserModel and is very easy to use.

# Usage

    rails g adauth:user_model

You can pass the name you want the model to have, and the name you want the migration, for example

    rails g adauth:user_model employee install_adauth

If you leave these options off the generator defaults to `user` and `create_users`

# Output

## app/models/{model_name}.rb

Empty model which includes Adauth::UserModel

See [[UserModel]] for the methods provided.