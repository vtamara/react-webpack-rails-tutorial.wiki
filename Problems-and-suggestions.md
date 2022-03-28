# Issues with `react-webpack-rails-tutorial`

* Documentation is not precise, for example `Procfile.hot`, `Procfile.static`, `Procfile.spec`, `Procfile.static.trace`, `Procfile.express` are mentioned in docs but they don't exist in repository.
* Choosing "React Router Demo" and "React demo" besides produce in terminal:
```
 [react_on_rails] Error: [@formatjs/intl Error MISSING_DATA] Missing locale data for locale: \"en\" in Intl.NumberFormat. Using default lo
cale: \"en\" as fallback. See https://formatjs.io/docs/react-intl#runtime-requirements for more details \n                                                      
```

# Issues running tests

```
% rake
...
n error occurred while loading ./spec/system/add_new_comment_spec.rb.                                                                                          
Failure/Error: background { visit root_path }                                                                                                                   
                                                                                                                                                                
NoMethodError:                                                                                                                                                  
  undefined method `background' for RSpec::ExampleGroups::AddNewComment::WhenReactRouter:Class                                                                  
  Did you mean?  around                                                                                                                                         
# ./spec/system/shared/contexts.rb:7:in `block in <top (required)>'                                                                                             
# ./spec/system/add_new_comment_spec.rb:8:in `block in <top (required)>'
# ./spec/system/add_new_comment_spec.rb:7:in `<top (required)>'
                          
An error occurred while loading ./spec/system/destroy_comment_spec.rb.
Failure/Error: background { visit comments_path }

NoMethodError:                          
  undefined method `background' for RSpec::ExampleGroups::DestroyAComment::WhenFromClassicPage:Class
  Did you mean?  around                 
# ./spec/system/shared/contexts.rb:16:in `block in <top (required)>'
# ./spec/system/destroy_comment_spec.rb:7:in `block in <top (required)>'
# ./spec/system/destroy_comment_spec.rb:6:in `<top (required)>'
```

Supposing that background would be the same that before (it is for feature test according to https://stackoverflow.com/questions/19798800/how-to-run-setup-once-for-several-scenarios-in-rails-capybara-test ).

After:
```
n error occurred while loading ./spec/system/add_new_comment_spec.rb.
Failure/Error: include_examples "New Comment Submission", true
                                                                                
ArgumentError:
  Could not find shared examples "New Comment Submission"
# ./spec/system/add_new_comment_spec.rb:10:in `block (3 levels) in <top (required)>'
# ./spec/system/add_new_comment_spec.rb:9:in `block (2 levels) in <top (required)>'
# ./spec/system/add_new_comment_spec.rb:8:in `block in <top (required)>'                                                                                        
# ./spec/system/add_new_comment_spec.rb:7:in `<top (required)>'
                                                                                
An error occurred while loading ./spec/system/edit_comment_spec.rb.
Failure/Error: include_context "Form Submitted", name: :edited_name

ArgumentError:
  Could not find shared context "Form Submitted"
# ./spec/system/edit_comment_spec.rb:16:in `block (3 levels) in <top (required)>'
# ./spec/system/edit_comment_spec.rb:13:in `block (2 levels) in <top (required)>'
# ./spec/system/edit_comment_spec.rb:10:in `block in <top (required)>'
# ./spec/system/edit_comment_spec.rb:7:in `<top (required)>'
Run options: include {:focus=>true}

```

In spec/system/shared/examples.rb changing
```
shared_examples "when New Comment Submission" do |expect_comment_count| 
```
with
```
shared_examples "New Comment Submission" do |expect_comment_count| 
```
And the same with other when in shared/examples.rb and shared/contexts.rb

After, something else runs but some errors:

```
Randomized with seed 52553                                                                                                                             [26/1208]
                                                                                                                                                                
Edit a comment                                                                                                                                                  
  when from classic page                                                                                                                                        
    when edit is submitted                                                                                                                                      
      comment is updated (FAILED - 1)                                                                                                                           
    when edit is submitted with blank fields                                                                                                                    
      comment is not updated (FAILED - 2)                                                                                                                       
                                                                                                                                                                
Git Commit SHA                                                                                                                                                  
  when .source_version file exists                                                                                                                              
    behaves like Git Commit SHA                                                                                                                                 
rm: .source_version: No such file or directory                                                                                                                  
      displays the current git commit (FAILED - 3)                                                                                                              
  when .source_version file does not exist                                                                                                                      
    behaves like Git Commit SHA                                                
      displays the current git commit (FAILED - 4)                                                                                                              
                                                                               
Add new comment                                                                
  when React Router                                                            
    with Inline Form                                                           
      the new comment is submitted with blank fields

```

And one that aborts the tests:

```
====> React On Rails: Checking files in /home/vtamara/comp/rails/shaka/react-webpack-rails-tutorial/public/packs-test for outdated/missing bundles based on sour
ce_path /home/vtamara/comp/rails/shaka/react-webpack-rails-tutorial/client/app                                                                                  
                                                                                                                                                                
                                                                                                                                                                
Detected the following stale generated files:         
  manifest.json                         
                                       
React on Rails will ensure your JavaScript generated files are up to date, using your
`cd "/home/vtamara/comp/rails/shaka/react-webpack-rails-tutorial" && ` command.                                                                                 
                                                                                
You are using the React on Rails test helper.
Either you used:                                                                
  ReactOnRails::TestHelper.configure_rspec_to_compile_assets or
  ReactOnRails::TestHelper.ensure_assets_compiled
but you did not specify the config.build_test_command

React on Rails is aborting your test run 

If you wish to use the config/webpacker.yml compile option for tests
them remove your call to the ReactOnRails test helper.

rake aborted!                           
Command failed with status (1): [rspec...]
```

By running 
RAILS_ENV=test bin/rails webpacker:compile

It doesn't abort anymore, the final result is:

```                                                                                                                                                           
Finished in 1.35 seconds (files took 6.55 seconds to load)                                                                                                      
50 examples, 48 failures   
```

The most common error was:
```
            NotImplementedError:                                                                                                                                
              Your OS is not supported by webdrivers gem.                                                                                                       
``` 

So trying tests in Ubuntu.

# Issues with webpack

* Too many dependencies.  Running `yarn` shows that this simple demo requires more than 50000 npm packages:

  ![many](https://user-images.githubusercontent.com/701221/159913718-12b033ab-5883-4ba8-ae50-2b2e68b07c05.png)

  And when webpack runs it requires around long time packing (aroun 10s in adJ):

  ![longpack](https://user-images.githubusercontent.com/701221/159918028-cf7c5364-f1b8-4c44-8299-02f17a00d7cf.png)



# Issues with shakapacker

* Documentation is not precise or clear in some points


# Issues with react_on_rails

* Proposes a different source_entry_path (/packs) of the proposed by shakapacker (/).  Why both don't propose the same one? Why not using `app/javascript` as source_entry_path and as analogous to `src`  in structures proposed like: <https://www.pluralsight.com/guides/file-structure-react-applications-created-create-react-app> ?
* Proposes app/javascript/bundles, each bundle is like a microapplication with actions/ constants/   layout/      routes/      store/ components/  containers/  reducers/    startup/  . Maybe useful for closed source components that cannot have npm package (?), maybe linking from one project to other, or managing like git submodules (?)
* Just after installing and trying to run it produces: 
```
19:22:48 wp-client.1 | [webpack-cli] Failed to load '/home/vtamara/comp/rails/shaka/tutorial_rwrt/config/webpack/webpack.config.js' config
19:22:48 wp-client.1 | [webpack-cli] Invalid options object. React Refresh Plugin has been initialized using an options object that does not match the API schem
a.   
```
I solve by changing in `config/webpack/development.js`  the line
```
sockPort: devServer.port
```
with
```
sockPort: +devServer.port
```

