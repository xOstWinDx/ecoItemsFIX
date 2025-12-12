# EcoItems + Nexo Compatibility Fix (Unofficial)

This guide explains how to manually patch `EcoItems` to fix the `ClassCastException: kotlin.io.FileTreeWalk` crash caused by a Kotlin version conflict when using **Nexo**.

> **⚠️ WARNING:** This is an unofficial workaround. I am not the developer of EcoItems. This involves editing bytecode. **Make a backup of your server before proceeding.** Do not distribute the patched jar file publicly, as it violates the plugin's ToS.

## Prerequisites
1. Download [**Recaf** (Java Bytecode Editor)](https://github.com/Col-E/Recaf/releases/latest).
2. Have your [`EcoItems.jar`](https://polymart.org/product/1241/ecoitems) ready.
3. Have your [`eco.jar` (core library)](https://polymart.org/product/773/eco) and your server core jar (e.g., `paper-1.21.1.jar`) ready for dependencies.

## Instructions

### Step 1: Prepare the Workspace
1. Open **Recaf**.
2. Drag and drop your `EcoItems.jar` into Recaf.
3. Go to **File -> Add to Workspace**.
4. Select and add your `eco.jar` and your server jar (Paper/Spigot).
   * *This is crucial so Recaf can understand the classes and compile the fix.*

### Step 2: Create the Helper Class
We need to add a pure Java class that handles file loading without using the conflicting Kotlin functions.

1. In the file tree, navigate to: `com/willfp/ecoitems/libreforge/loader/`
2. Right-click on the `loader` folder -> **Add Class**.
3. Name: `EcoFixer`
4. Paste the following code into the editor:

```java
package com.willfp.ecoitems.libreforge.loader;

import com.willfp.ecoitems.libreforge.loader.configs.ConfigCategory;
import com.willfp.ecoitems.libreforge.loader.internal.configs.RegistrableConfig;
import com.willfp.eco.core.config.ConfigExtensions;
import com.willfp.eco.core.config.interfaces.Config;
import java.io.File;
import java.util.LinkedHashSet;
import java.util.Set;
import java.nio.file.Files;

public class EcoFixer {

    public static Set fix(LibreforgePlugin plugin, ConfigCategory category, String path) {
        Set results = new LinkedHashSet();
        
        // Get the target folder
        File root = new File(plugin.getDataFolder(), path);

        if (!root.exists()) {
            return results;
        }

        try {
            // Pure Java implementation (bypassing Kotlin FileTreeWalk)
            Files.walk(root.toPath())
                .filter(p -> Files.isRegularFile(p))
                .forEach(p -> {
                    File file = p.toFile();
                    String name = file.getName();

                    // Validate filename
                    if (name.endsWith(".yml") && !name.startsWith("_")) {
                        try {
                            String id = name.substring(0, name.length() - 4);
                            
                            // Read config using Eco API
                            Config config = ConfigExtensions.readConfig(file);
                            
                            // Add to results
                            results.add(new RegistrableConfig(config, file, id, category));
                        } catch (Exception e) {
                            e.printStackTrace();
                        }
                    }
                });
        } catch (Exception e) {
            e.printStackTrace();
        }

        return results;
    }
}
```
5. Press `CTRL + S` to save. Ensure there are no compilation errors (red underlines).

### Step 3: Redirect the Logic
Now we need to tell the plugin to use our new class instead of the broken one.

1. In the file tree, find the class: `com/willfp/ecoitems/libreforge/loader/LibreforgePlugin`
2. Find the method named `doFetchConfigs`.
3. Right-click on the method -> **Edit method in assembler**.
4. Delete everything in the window and paste this exact code:

```assembly
.signature "(Lcom/willfp/ecoitems/libreforge/loader/configs/ConfigCategory;Ljava/lang/String;)Ljava/util/Set<Lcom/willfp/ecoitems/libreforge/loader/internal/configs/RegistrableConfig;>;"
.method private final doFetchConfigs (Lcom/willfp/ecoitems/libreforge/loader/configs/ConfigCategory;Ljava/lang/String;)Ljava/util/Set; {
    parameters: { this, v1, v2 },
    code: {
        aload this
        aload v1
        aload v2
        invokestatic com/willfp/ecoitems/libreforge/loader/EcoFixer.fix (Lcom/willfp/ecoitems/libreforge/loader/LibreforgePlugin;Lcom/willfp/ecoitems/libreforge/loader/configs/ConfigCategory;Ljava/lang/String;)Ljava/util/Set;
        areturn
    }
}
```
5. Press `CTRL + S` to save.

### Step 4: Export
1. Go to **File -> Export Program**.
2. Save your new jar file (e.g., `EcoItems-Fixed.jar`).
3. Upload to your server and restart.

---
*This guide is provided "as is". I am not responsible for any issues that may arise.*
