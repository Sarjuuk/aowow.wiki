# sounds_files

**Table purpose:** Stores sounds files data used by Aowow.

## Rebuild

- **Setup script:** [sounds.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/sounds.ss.php). **Command:** `php aowow --sql=sounds`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(6)` | No | `—` |
| [`file`](#file) | `varchar(75)` | No | `—` |
| [`path`](#path) | `varchar(75)` | No | `—` |
| [`type`](#type) | `enum('OGG','MP3')` | No | `—` |

## Description

### id

Sound file ID; negative IDs indicate that the client file was not found.

<br>

### file

Client sound file name.

<br>

### path

Path to the sound file in the client data.

<br>

### type

Audio format:

| Value | Format |
|---|---|
| `OGG` | Ogg Vorbis |
| `MP3` | MPEG audio |

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)
