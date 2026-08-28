The search box takes E-Hentai style filters. Terms are separated by spaces and **all** of them
have to match. Currently there is no `OR` logic.

### Namespaces
| Namespace | Aliases | Matches against | Example |
  |---|---|---|---|
  | `circle` | `group` | circle name (`t_circle.name`) | `circle:sound_factory` |
  | `tag` | `tags` | tag name | `tag:癒し` |
  | `va` | `cv`, `voice` | voice actor name | `va:"山田 太郎$"` |
  | `illustrator` | `illust` | illustrator name | `illust:foo` |
  | `script_writer` | `scriptwriter`, `scenario`, `script` | script writer name | `scenario:bar` |
  | `series` | — | series name | `series:"シリーズ名"` |
  | `author` | — | author name (作者) | `author:baz` |
  | `title` | — | `t_work.title` only | `title:夏の思い出` |
  | `id` | — | work id; `RJ123456` / `123456` / `d215444` / `d_215444` resolve to that work, anything else is a substring match on the id | `id:d215444` |
  | *(none)* | — | all of the above at once, ORed: title, circle, tag, va, illustrator, script writer, series, author. A token that looks like a work code
  becomes an id lookup instead | `癒し` |

### Example
| Query | Matches |
|-------|---------|
| `va:"space separated name"` | works whose voice actor name contains that phrase |
| `va:"space separated name$"` | ...whose VA name **is** exactly that (`$` anchors the match) |
| `circle:underscore_name` | an unquoted `_` stands for a space — same as `circle:"underscore name"` |
| `-tag:NTR` | a leading `-` excludes; here: everything *not* tagged NTR |
| `circle:foo va:bar 夏` | all three at once |
| `RJ123456`, `123456` | that one DLsite work |
| `d215444` (or `d_215444`) | that one Fanza work — ids are stored without the `_`, since `_` means a space |
| `夏の思い出` | plain text, matched against every metadata field |

Plain text with several words matches works containing **each** word; quote it
(`"夏の思い出"`) to search for the whole phrase.