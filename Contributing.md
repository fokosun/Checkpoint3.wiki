So, for the purpose of building this API, i used [Slim](http://www.slimframework.com/).

Your composer.json should look like this:


        "require": {
        "slim/slim": "^2.6",
        "vlucas/phpdotenv": "^2.1",
        "slim/twig-view": "^2.0"
    },

    "require-dev":
    {
        "phpunit/phpunit": "^5.0"
    },

     "autoload":
     {
        "psr-4":
        {
            "Florence\\" : "src/"
        },

        "classmap": ["src/"]
    },

    "autoload-dev": {
        "psr-4": {
            "Florence\\Test\\": "tests/"
        },
        "classmap": ["tests/"]
    }
    
Please it's important to namespace all your classes under "Florence".
All pull requests should be sent against the staging branch. Kindly resolve every merge conflict that may arise before sending a pull request.

**Happy coding**



