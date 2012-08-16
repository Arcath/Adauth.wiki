Adauth provides easy to use Active Directory authentication for Rails. All you need to do is point Adauth at a DC on your domain and away you go!


# Installation

Adauth is available as a gem and can be installed by adding

    gem 'adauth'

to your Gemfile and then running

    bundle install

You then need to run the config generator to create the adauth intializer file. This is done by issuing this command

    rails g adauth:config

This creates a config file for example.com with the DC at 127.0.0.1 with some helpful comments for each value. See [[Configuring]] for more info on each value.

# Guides

* [[Migrating from 1.x to 2.x]]

## Configuring

* [[Setup on External Hosting]]
* [[Restricting to Set Groups]]
* [[Restricting to Set OUs]]

## Generators

* [[Config Generator]]
* [[Sessions Generator]]
* [[User Model Generator]]
* [[Running all the Generators]]

## Methods

* [[UserModel]]

## Developing

* [Documentation](http://rubydoc.info/github/Arcath/Adauth/master/frames)
* [[Running the Tests]]

## Using with Other Gems

* [[Using with CanCan]]