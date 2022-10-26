Inline mode is intended to be used inside various scripts.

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

## JSON Output Examples

```shell
mangal inline -S Mangapill --query "death note" --manga first --chapters 0 --populate-pages --json
```

<details>
<summary>Output</summary>

```json
{
  "Manga": [
    {
      "Name": "Death Note",
      "URL": "https://mangapill.com/manga/938/death-note",
      "Index": 0,
      "ID": "death-note",
      "Chapters": [
        {
          "Name": "Chapter 1",
          "URL": "https://mangapill.com/chapters/938-10001000/death-note-chapter-1",
          "Index": 1,
          "ID": "death-note-chapter-1",
          "Volume": "",
          "Pages": [
            {
              "URL": "https://cdn.readdetectiveconan.com/file/mangap/938/10001000/1.jpg",
              "Index": 0,
              "Extension": ".jpg"
            }
            // other pages...
          ]
        }
      ],
      "Metadata": {
        "Genres": [
          "Drama",
          "Mystery",
          "Psychological",
          "Supernatural",
          "Thriller"
        ],
        "Summary": "When Light Yagami finds a notebook giving him power over death, will he use it for good—or evil?\n\nLight Yagami is an ace student with great prospects—and he’s bored out of his mind. But all that changes when he finds the Death Note, a notebook dropped by a rogue Shinigami death god. Any human whose name is written in the notebook dies, and Light has vowed to use the power of the Death Note to rid the world of evil. But will Light succeed in his noble goal, or will the Death Note turn him into the very thing he fights against?\n\n(Source: Viz Media)",
        "Author": "",
        "Cover": "https://s4.anilist.co/file/anilistcdn/media/manga/cover/large/nx30021-qfGufBWpSX1z.jpg",
        "Tags": [
          "Detective",
          "Police",
          "Tragedy",
          "Anti-Hero",
          "Crime",
          "Urban Fantasy",
          "Male Protagonist",
          "Philosophy",
          "Espionage",
          "Gods",
          "Primarily Male Cast",
          "Shounen",
          "Time Skip",
          "Amnesia",
          "Politics",
          "Demons",
          "Foreign"
        ],
        "Characters": [
          "Ryuk",
          "Misa Amane",
          "Mihael Keehl",
          "L Lawliet",
          "Nate River",
          "Light Yagami"
        ],
        "Status": "FINISHED",
        "StartDate": {
          "Year": 2003,
          "Month": 12,
          "Day": 1
        },
        "EndDate": {
          "Year": 2006,
          "Month": 5,
          "Day": 15
        },
        "Synonyms": [
          "デスノート",
          "Ölüm Defteri",
          "Death Note - Zápisník smrti",
          "Beležnica smrti",
          "Τετράδιο θανάτου"
        ],
        "URLs": [
          "https://anilist.co/manga/30021",
          "https://mangaplus.shueisha.co.jp/titles/100008",
          "https://www.viz.com/shonenjump/chapters/death-note",
          "https://myanimelist.net/manga/21"
        ]
      }
    }
  ]
}
```
</details>


```shell
# Chainsaw Man https://anilist.co/manga/105778/
mangal inline anilist search --id 105778
```

<details>
<summary>Output</summary>

```json
{
  "url": "",
  "title": {
    "romaji": "Chainsaw Man",
    "english": "Chainsaw Man",
    "native": "チェンソーマン"
  },
  "id": 105778,
  "description": "The name says it all! Denji's life of poverty is changed forever when he merges with his pet chainsaw dog, Pochita! Now he's living in the big city and an official Devil Hunter. But he's got a lot to learn about his new job and chainsaw powers!<br>\n<br>\n(Source: MANGA Plus)<br>\n<br>\n<i>Notes:<br>\n- Nominated for the 2020 Manga Taisho Award.<br>\n- Winner of the 2021 Kono Manga ga Sugoi Award.<br>\n- Winner of the 66th Shogakukan Manga Award in the shounen category.<br>\n- Winner of the 2021 Harvey Award for Best Manga.<br>\n- Chapters 1-97 were released in Weekly Shounen Jump from Dec 3, 2018 to Dec 13, 2020. The series resumed from Ch. 98 in Shounen Jump+ on July 12, 2022</i>",
  "coverImage": {
    "extraLarge": "https://s4.anilist.co/file/anilistcdn/media/manga/cover/large/bx105778-82gwrvQV6OBc.png"
  },
  "tags": [
    {
      "name": "Demons"
    },
    {
      "name": "Urban Fantasy"
    },
    {
      "name": "Gore"
    },
    {
      "name": "Male Protagonist"
    },
    {
      "name": "Body Horror"
    },
    {
      "name": "Cosmic Horror"
    },
    {
      "name": "Tragedy"
    },
    {
      "name": "Survival"
    },
    {
      "name": "Urban"
    },
    {
      "name": "Coming of Age"
    },
    {
      "name": "Dissociative Identities"
    },
    {
      "name": "Memory Manipulation"
    },
    {
      "name": "Surreal Comedy"
    },
    {
      "name": "Work"
    },
    {
      "name": "Human Pet"
    },
    {
      "name": "Guns"
    },
    {
      "name": "Monster Boy"
    },
    {
      "name": "Shounen"
    },
    {
      "name": "Assassins"
    },
    {
      "name": "Revenge"
    },
    {
      "name": "Monster Girl"
    },
    {
      "name": "Ensemble Cast"
    },
    {
      "name": "Slapstick"
    },
    {
      "name": "Shapeshifting"
    },
    {
      "name": "Politics"
    },
    {
      "name": "Anti-Hero"
    },
    {
      "name": "Primarily Teen Cast"
    },
    {
      "name": "Afterlife"
    },
    {
      "name": "Nudity"
    },
    {
      "name": "Alternate Universe"
    },
    {
      "name": "Angels"
    },
    {
      "name": "Delinquents"
    },
    {
      "name": "School"
    },
    {
      "name": "Amnesia"
    },
    {
      "name": "Cannibalism"
    },
    {
      "name": "Mafia"
    },
    {
      "name": "War"
    },
    {
      "name": "Meta"
    },
    {
      "name": "Yakuza"
    },
    {
      "name": "Philosophy"
    },
    {
      "name": "Necromancy"
    },
    {
      "name": "Age Gap"
    },
    {
      "name": "Love Triangle"
    },
    {
      "name": "Zombie"
    },
    {
      "name": "Primarily Adult Cast"
    },
    {
      "name": "Found Family"
    },
    {
      "name": "Chimera"
    },
    {
      "name": "LGBTQ+ Themes"
    },
    {
      "name": "Time Skip"
    }
  ],
  "genres": [
    "Action",
    "Comedy",
    "Drama",
    "Horror",
    "Supernatural"
  ],
  "characters": {
    "nodes": [
      {
        "name": {
          "full": "Denji"
        }
      },
      {
        "name": {
          "full": "Power"
        }
      },
      {
        "name": {
          "full": "Makima"
        }
      },
      {
        "name": {
          "full": "Aki Hayakawa"
        }
      },
      {
        "name": {
          "full": "Asa Mitaka"
        }
      }
    ]
  },
  "startDate": {
    "year": 2018,
    "month": 12,
    "day": 3
  },
  "endDate": {
    "year": 0,
    "month": 0,
    "day": 0
  },
  "synonyms": [
    "CSM",
    "رجل المنشار",
    "Человек-бензопила",
    "체인소 맨",
    "鏈鋸人",
    "電鋸人",
    "电锯人",
    "链锯人"
  ],
  "status": "RELEASING",
  "idMal": 116778,
  "siteUrl": "https://anilist.co/manga/105778",
  "countryOfOrigin": "JP",
  "externalLinks": [
    {
      "url": "https://www.viz.com/shonenjump/chapters/chainsaw-man"
    },
    {
      "url": "https://www.shonenjump.com/j/rensai/chainsaw.html"
    },
    {
      "url": "https://mangaplus.shueisha.co.jp/titles/100037"
    },
    {
      "url": "https://shonenjumpplus.com/episode/10834108156650024834"
    },
    {
      "url": "https://shonenjumpplus.com/episode/3270375685341574016"
    },
    {
      "url": "https://mangaplus.shueisha.co.jp/titles/300002"
    },
    {
      "url": "https://mangaplus.shueisha.co.jp/titles/700011"
    },
    {
      "url": "https://mangaplus.shueisha.co.jp/titles/200098"
    }
  ]
}
```
</details>