### Changes

```
fuel@fuel-PC-mint ~/Code/peatio-workbench/app/peatio $ git diff
diff --git a/bin/setup b/bin/setup
index c141f83..7ae144e 100755
--- a/bin/setup
+++ b/bin/setup
@@ -5,10 +5,12 @@ APP_ROOT = File.expand_path('../../', __FILE__)
 
 Dir.chdir APP_ROOT do
   puts "\n=== Copying config files ==="
-  system 'bin/init_config'
+  #system 'bin/init_config'
 
   puts "\n=== Install yarn packages ==="
-  system 'bin/rake yarn:install'
+
+  #system 'bin/rake yarn:install'
+  #system 'bin/rake tmp:create yarn:install assets:precompile'
 
   puts "\n=== Removing old logs and tempfiles ==="
   system 'rm -f log/* log/daemons/*'
```
