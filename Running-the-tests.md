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

TODO