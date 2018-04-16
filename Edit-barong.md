Welcome to the workbench wiki!
```
fuel@fuel-PC-mint ~/Code/peatio-workbench/app/barong $ git diff
diff --git a/Dockerfile b/Dockerfile
index d268ccf..44d8c8f 100644
--- a/Dockerfile
+++ b/Dockerfile
@@ -43,7 +43,7 @@ RUN chown -R app:app /home/app
 
 USER app
 
-RUN bundle exec rake tmp:create yarn:install assets:precompile
+#RUN bundle exec rake tmp:create yarn:install assets:precompile
 
 # Expose port 8080 to the Docker host, so we can access it
 # from the outside.
diff --git a/bin/setup b/bin/setup
index 5a10056..cbf6633 100755
--- a/bin/setup
+++ b/bin/setup
@@ -17,13 +17,13 @@ end
 
 chdir APP_ROOT do
   puts "\n== Removing old logs and tempfiles =="
-  system! 'bin/rails log:clear tmp:clear'
+  system! 'bin/rails log:clear tmp:clear db:reset'
 
   puts "\n== Preparing database =="
   system! 'bin/rails db:create db:migrate'
 
-  puts "\n== Seeding database =="
-  system! 'bin/rails db:seed'
+  #puts "\n== Seeding database =="
+  #system! 'bin/rails db:seed'
 
   puts "\n=== Preparing assets ==="
   system! 'bin/rake yarn:install assets:precompile'
```