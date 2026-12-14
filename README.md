# Fanboy's Annoyance List - uBO build mirror

Independent, automatically generated distribution of **Fanboy's Annoyance List (uBlock Origin edition)**.

The filtering rules are **not authored or maintained here**. The authoritative upstream is [easylist/easylist](https://github.com/easylist/easylist). Starting from its [`fanboy-annoyance-uBO.template`](https://github.com/easylist/easylist/blob/master/fanboy-annoyance-uBO.template), this mirror compiles a modified combined subscription that also merges in [`fanboy-agegate.template`](https://github.com/easylist/easylist/blob/master/fanboy-agegate.template) (plus `fanboy_agegate_specific_block.txt`) and the `fanboy_newsletter_shopping_*` lists, then publishes the result at a single URL. This project is not affiliated with or endorsed by EasyList/Fanboy.

## Subscribe

The generated list is served at:

```text
https://raw.githubusercontent.com/Dabrogost/fanboy-annoyance-mirror/main/fanboy-annoyance.txt
```

## Automated updates

GitHub Actions runs once daily. (05:00 UTC)

The workflow:

1. Clones the latest EasyList repository.
2. Uses the same `python-abp` `flrender` compiler used in EasyList's official build workflow.
3. Combines `fanboy-annoyance-uBO.template` with `fanboy-agegate.template` (including `fanboy_agegate_specific_block.txt`) and the `fanboy_newsletter_shopping_*` lists, injects the mirror attribution/modification notice, and renders one combined list.
4. Validates the output is plausible, contains uBO scriptlets, and includes the required attribution/modification notice.
5. Commits and publishes only when the filtering rules change (ignores build-timestamp-only differences).

If the upstream fetch, compilation, or validation fails, the workflow fails **without replacing the previously published list**.

## Credits and licensing

- **Upstream attribution:** All filter rules and source templates are the work of **The EasyList authors (https://easylist.to/)** from [easylist/easylist](https://github.com/easylist/easylist).
- **Modifications:** `fanboy-annoyance.txt` is an independent, modified combined build (not affiliated with or endorsed by EasyList/Fanboy) that appends Fanboy Agegate (including `fanboy_agegate_specific_block.txt`) and Fanboy Newsletter Shopping rules onto `fanboy-annoyance-uBO.template`.
- **Filter list license:** Upstream EasyList content is dual-licensed under **GNU General Public License v3.0 or later (`GPL-3.0-or-later`)** and **Creative Commons Attribution-ShareAlike 3.0 Unported or later (`CC-BY-SA-3.0-or-later`)** (see [EasyList's licensing information](https://easylist.to/pages/licence.html)). This mirror distributes `fanboy-annoyance.txt` under `GPL-3.0-or-later` (and upstream's dual license remains noted in the header).
- **Repository tooling license:** This repository's build workflow and validation scripts are licensed under **GPL-3.0-or-later** — see [LICENSE](./LICENSE).
- **Redistribution note:** Preserve the attribution, license notice, and modification notice in the header when redistributing.
