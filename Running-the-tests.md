Adauths tests are written in rspec and can be run using the command `rspec spec/` in the root of adauth, before you can run the tests you need to create a file called test_data.yml in your spec folder. This file needs to contain a few details about a domain to test against.

# test_data.yml

## sample

    domain:
        domain: example.com
        server: dc01.example.com
        base: "dc=example, dc=com"
        port: 389
        pass_allowed_groups:
            - Group1
        fail_allowed_groups:
            - Group2
        pass_allowed_ous:
            - Ou1
        fail_allowed_ous:
            - Ou2

    user:
        login: username
        password: Password
        group: Group1
        ou: Ou1
        email: "username@example.com"

## Explanation

The domain portion of this file is pretty self explanatory, they are the same as the code above for creating a domain connection. ALL options need to be set here.

The pass and fail allowed groups need to be an array with pass containing a group that the test user is a member of and fail containing a group that the test user isn’t a member of. (The fail group doesn’t have to exist)

The user is a user capable of logging into the domain, you can use your account here or any account on the domain. The group attribute needs to be set to a group that you are a member of so that the tests can make sure that the correct groups are picked up from AD.

Don’t worry about this file making it into a pull request, it is in the .gitignore file so unless you remove it from there it wont be comitted.

If you make any additions/changes please add some tests for them.