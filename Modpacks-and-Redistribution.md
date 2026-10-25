This page explains how you may include addons covered by Lvnatic's General License v1.3 in Minecraft Java Edition modpacks, and when distributing copies of those addons requires permission. The rules apply to both client and server modpacks.

## What the license says

**Including the original addon — §4, Redistribution**

> Unmodified Licensed Content may be included in publicly distributed Minecraft Java Edition modpacks, including client and server modpacks, without additional authorization if the modpack is distributed through an Official Distribution Source of each included Licensed Project and complies with Section 3 and applicable platform rules.

An *Official Distribution Source* is a platform where I, Lvnatic personally published the project, such as Modrinth, CurseForge, or GitHub when applicable. The authorization is based on the project, rather than whether that exact version is available on the same platform (Definitions).

---

**Modpacks hosted elsewhere — §4, Redistribution**

> A modpack or Independent Project distributed elsewhere may reference a Licensed Project and direct users to obtain it separately from an Official Distribution Source, provided it does not itself redistribute the Licensed Content.

You can link to the official download even if your modpack is hosted on a platform where the addon itself is not officially available. Linking to a file is not the same as redistributing it so that would be a good workaround if your modpack can't include the project because they are not on the same platform.

--- 

**Modified or separate uploads — §4, Redistribution**

> Public distribution of Modified Copies, including Modified Copies within modpacks, likewise requires prior Written Authorization, **except for the external gameplay-data overrides expressly permitted by Section 5**.

In other words, bundling an edited original JAR or ZIP is **not** covered by the ordinary modpack permission. You can achieve many gameplay changes using separately distributed datapacks, configurations, or compatibility addons instead (§5).

--- 

**Credits — §3, Attribution**

A publicly distributed modpack must identify me, Lvnatic and each included Licensed Project, with an official project link where reasonably possible. Automatic platform attribution, such as a Modrinth dependency listing, is sufficient if it identifies the relevant project and provides an official link where reasonably possible (§3). Don't delete existing license, copyright, and contributor notices inside the addon/mod files (§3).

## Practical examples

| Example | Allowed? | Why? |
| --- | --- | --- |
| Including the unmodified addon in a free Modrinth modpack when the project is officially on Modrinth | ✅ Yes | Standard modpack inclusion is permitted by §4, subject to credits and platform rules. |
| Including it in a server modpack under the same conditions | ✅ Yes | §4 treats client and server modpacks equally. |
| Publishing a CurseForge pack that **links to** an addon available only on Modrinth and asks users to install it separately | ✅ Yes | An external reference does not redistribute the original file (§4). |
| Bundling that Modrinth-only addon directly inside the CurseForge pack | ❌ Not under the general permission | Public modpacks redistributing the addon must use an Official Distribution Source (§4). |
| Adding your own external recipe or spawn-balancing datapack | ✅ Yes | Independently developed overrides, including qualifying gameplay-data adaptations, are permitted (§5). |
| Editing the addon JAR to remove Pokémon or features and uploading the edited JAR inside your public modpack | ❌ Not without permission | Public distribution of a Modified Copy requires Written Authorization (§4). |
| Uploading the original JAR again as your own Modrinth project | ❌ Not without permission | Standalone reuploads remain restricted even on official platforms (§4). |
| Making a free modpack with optional donations or ordinary platform rewards | ✅ Yes | Payment isn't required to obtain the modpack (§7). |
| Restricting download of a modpack containing the addon to paid subscribers | ❌ Not without permission | Public modpacks redistributing Licensed Content must be freely accessible (§7). |
| Publishing a paid independent installation or configuration service without distributing the addon itself | ✅ Generally yes | Independent services are not prohibited merely because they work with the addon (§7). |

> [!IMPORTANT]
> **Modpack permission is not permission to publish a modified addon.** You may freely distribute your own qualifying external integrations, but distributing altered original JARs, ZIPs, code, or protected assets publicly needs Written Authorization (§§4–6).

## Public redistribution and required notices

For authorized public modpacks, §3 requires reasonably accessible credit to each project and Lvnatic. It does **not** require modpack creators to research and individually list every contributor; existing notices included with the original files must be preserved. Any authorized public distribution of a modified original file must also be clearly identified as modified (§3).

Modpack creators must also follow any applicable distribution-platform requirements and third-party licenses (§§4 and 8).

## Related pages

- [[Private Use and Content Creation]] — private modpacks and sharing with friends
- [[Addons, Modifications and Assets]] — external datapacks, patches, models, and textures
- [[Public Servers and Monetization]] — server authorization and monetization rules
- [Lvnatic's General License](https://github.com/Lvnatic-T/Lost-Lore/blob/main/LICENSE.md) — complete legal text

*This page explains license v1.3. The applicable license text governs in case of a discrepancy, and older releases may use earlier license versions (§10).*
