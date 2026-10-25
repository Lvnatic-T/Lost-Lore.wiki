This page explains how Lvnatic's General License v1.3 treats independent compatibility addons, datapacks, resource packs, gameplay overrides, forks, and protected creative assets.

## What the license says

**Independent projects — §5, Modifications and Independent Projects**

> You may independently create, publish, and monetize mods, addons, datapacks, resource packs, scripts, compatibility patches, and other projects that interact with, extend, or alter the behavior of a Licensed Project, without additional permission.

You may make an independently written integration, including one that changes the original addon's behavior at runtime. Compatibility with the original project can be required or optional. You own your independent original work (§1).

---

**Gameplay-data overrides — §5**

> As a specific exception, **external gameplay-data overrides** may reproduce or adapt existing gameplay-data files, including recipes, spawn data, or similar functional data, when used to alter a Licensed Project through a separate datapack or comparable integration that requires the original project to function.

This is an express exception for gameplay data. It does **not** extend to protected Java code or artistic assets simply because those are stored as JSON files (§§5–6).

---

**Asset reuse — §6, Asset Usage**

> Independently created original replacements and projects that reference assets from a separately installed Licensed Project without copying or redistributing them are permitted.

Referencing an installed model at runtime is different from copying that model into your own download. Recoloring, converting, or closely recreating protected assets for independent public distribution normally requires authorization from the relevant rights holder (§6).

---

**Modified copies and ports — §5**

> Public distribution of Modified Copies, standalone forks, or other projects containing unauthorized copies or adaptations of protected code or creative assets requires prior Written Authorization, except as otherwise expressly permitted above or by applicable law.

This is not limited to Java Edition. Public Bedrock conversions incorporating protected original files or assets follow the same rule (§§5–6). A genuinely independent Bedrock project with original code and assets is not prohibited merely for having similar functionality.

## Practical examples

| Example | Allowed? | Why? |
| --- | --- | --- |
| Publishing a separately written datapack that adjusts Pokémon spawn rates | ✅ Yes | External gameplay-data modifications are permitted under §5. |
| Copying an original spawn-pool JSON, changing its values, and shipping it as an external datapack requiring the original addon | ✅ Yes | This falls within §5's specific gameplay-data override exception. |
| Developing your own compatibility mod that uses Mixins to alter runtime behavior | ✅ Yes | Independent runtime integrations are permitted (§5), provided they don't redistribute unauthorized protected code. |
| Making an original texture or model that replaces an existing one through an external resource pack | ✅ Yes | Independently created replacements are permitted (§§5–6), subject to applicable third-party rights. |
| Referencing models already installed with the original addon in your own mod | ✅ Yes | Runtime references without copying or redistributing the models are permitted (§6). |
| Recoloring an original texture and distributing it as your own resource pack | ❌ Not without permission | An adapted artistic asset remains subject to §6. |
| Copying an original `.geo.json` model or `.animation.json` animation into a separate project | ❌ Not without permission | Models and animations are creative assets regardless of their JSON format (§§5–6). |
| Copying substantial original Java code into your independently distributed addon | ❌ Not without permission | The independent-project permission does not authorize reproducing protected program code (§5). |
| Uploading a modified JAR, public fork, or Bedrock conversion based on the original files | ❌ Not without permission | Public Modified Copies and conversions are subject to §§4–6, regardless of edition. |
| Developing a completely original Bedrock addon with similar mechanics | ✅ Not prohibited by this license merely for similarity | Independent functionality alone does not grant Lvnatic ownership (§§1 and 5); other rights may apply. |

> [!IMPORTANT]
> **Needing the original addon is not, by itself, permission to reuse its protected code or artwork.** The separate gameplay-data exception in §5 is deliberate; it does not authorize copied textures, models, animations, sounds, or other creative assets.

## Attribution and authorization

Independent projects that do not distribute protected Licensed Content aren't required to credit Lvnatic merely for being compatible (§3), although clear dependency links are helpful to users. If your public project needs to redistribute an original file, modified JAR, or protected asset, obtain permission for that specific use. Any authorized public modified copy must be identified as modified, and existing legal notices must be preserved (§3).

Third-party contributors may hold the rights to particular assets. Their applicable permissions remain relevant (§8).

## Related pages

- [[Private Use and Content Creation]] — private modifications and illustrative media use
- [[Modpacks and Redistribution]] — when public distributions may include original files
- [[Public Servers and Monetization]] — public server rights and sale of in-game content
- [Lvnatic's General License](https://github.com/Lvnatic-T/Lost-Lore/blob/main/LICENSE.md) — complete legal text

*This page explains license v1.3. The applicable license text governs in case of a discrepancy, and older releases may use earlier license versions (§10).*
