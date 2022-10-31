Inline mode is intended to be used inside various scripts.

<img width="700px" alt="Usage example" src="https://user-images.githubusercontent.com/62389790/199019520-707df385-8de2-46ed-ac29-d9a5d9fb0d2d.gif" />


## Command Examples

Search for "death note" manga using Manganato source and print results to stdout in json format

```shell
mangal inline -S "Manganato" --query "death note" --json
```

Download the first 3 chapters of "Bleach" from Mangapill in CBZ format (indices start from 0 for selectors)

```shell
mangal inline -S Mangapill --query "bleach" --manga first --chapters 0-2 --download --format cbz
```

Use different anilist manga (id 97852) for all mangas with the title "Komi-San Wa Komyushou Desu"

```shell
mangal inline anilist set --name "Komi-San Wa Komyushou Desu" --id 97852
```

Search for chainsaw man on anilist

```shell
mangal inline anilist search --name "Chainsaw Man"
```

## JSON Output Schemas

You can generate [JSON Schema](https://json-schema.org) by running

```shell
mangal inline schema
```

And for anilist search

```shell
mangal inline schema --anilist
```

You can view a sample JSONs based on those schemas at [json-schema-faker.js.org](https://json-schema-faker.js.org)
