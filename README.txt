DonutSMP payment alerts, Minecraft 26.2 (Fabric)
Adapted from cKoifa/donut-donation-alerts (CC0), with lower tiers.

GET THE MOD FILE (free GitHub account)
1. Unzip this. Make a new GitHub repository.
2. "Add file" > "Upload files": drag in everything inside the folder.
3. The .github folder is often hidden. If it did not upload: "Add file" > "Create new file",
   name it .github/workflows/build.yml and paste in the contents of that file.
4. Open "Actions" > "Build mod". When it is green, download "your-mod" and unzip it.

INSTALL
Install Fabric Loader for 26.2, then put Fabric API and the donut-donation-alerts jar
(not the "sources" one) in your mods folder.

TEST
/donationalert test 100K   (golden full screen)
/donationalert test 10M    (biggest)
/donationalert testall

CHECK DonutSMP's rules on client mods before using it.
