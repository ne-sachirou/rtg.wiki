```diff
diff --git a/apps/rtg/lib/rtg/application.ex b/apps/rtg/lib/rtg/application.ex
index 779e3b0..9933836 100644
--- a/apps/rtg/lib/rtg/application.ex
+++ b/apps/rtg/lib/rtg/application.ex
@@ -14,7 +14,7 @@ defmodule Rtg.Application do
 
     Supervisor.start_link(
       [
-        supervisor(Rtg.Repo, [])
+        # supervisor(Rtg.Repo, [])
       ],
       strategy: :one_for_one,
       name: Rtg.Supervisor
diff --git a/mix.exs b/mix.exs
index 376394b..e292687 100644
--- a/mix.exs
+++ b/mix.exs
@@ -24,7 +24,7 @@ defmodule Rtg.Umbrella.Mixfile do
       "rtg.format": deftask("format", "run format"),
       "rtg.outdated": deftask("hex.outdated", "run outdated"),
       "rtg.release": deftask("compile", "run release"),
-      "rtg.setup": deftask(["deps.get", "ecto.create", "ecto.migrate"], "install")
+      "rtg.setup": deftask(["deps.get"], "install")
     ]
   end
```