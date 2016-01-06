Common procedures
=================

Modifying a sub on the go
-------------------------

Here's an example of how to modify a sub on the go. Let `rspec_match_result` be the sub:

1. Cd to sub's directory **inside your current project**:

    ```sh
    $ cd /path/to/project
    $ cd vendor/subs/rspec_match_result
    ```

2. **Install** sub's development **bundle**:

    ```sh
    $ bundle install --path vendor/bundle
    ```

3. **Edit** the sub:

    ```sh
    $ vi lib/rspec/match_result.rb
    (edit)
    $ vi spec/lib/rspec/match_result_spec.rb
    (edit)
    ```

4. Run the **specs**:

    ```sh
    $ bundle exec rspec
    ```

5. **Push your changes NOW** to the sub's repo:

    ```sh
    $ git commit -a
    $ git push origin master
    ```

That's it for the sub update. Now, in other projects using the updated sub, you can do a:

```sh
$ git submodule update --remote
```

All done!