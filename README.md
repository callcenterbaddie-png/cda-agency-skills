# cda-agency-skills

A small Claude plugin marketplace that repackages two third-party design skills so they
load cleanly in **Claude Cowork**. Both upstream repos ship manifests that Cowork's
marketplace parser rejects (one uses a non-standard `skills` field, the other a
`git-subdir` source object). This marketplace wraps each as a standard plugin with a
plain relative `source` path, which Cowork accepts.

## Add in Cowork

Customize → Plugins → **+** → Add marketplace →

```
https://github.com/callcenterbaddie-png/cda-agency-skills
```

Then install **taste-skill** and **ppt-master** from the list.

## Plugins

| Plugin | Skill | Upstream |
|---|---|---|
| `taste-skill` | `design-taste-frontend` | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) |
| `ppt-master` | `ppt-master` | [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) |

> `ppt-master` uses Python post-processing scripts. Run `pip install -r requirements.txt`
> inside the installed `ppt-master` skill directory if you need PPTX generation.

## Credits & license

Both skills are the work of their original authors and are included **unmodified** under
their original **MIT** licenses, preserved in each plugin directory:

- `plugins/taste-skill/LICENSE` — © leonxlnx
- `plugins/ppt-master/LICENSE` — © Hugo He

This wrapper repository only adds manifest files; it claims no ownership of the skills.
