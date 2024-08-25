# Nousad Filesystem (NSFS) version *1.0*

## Global structure

```json
{
        "type": "NS-FILESYSTEM",
        "version": "1.0",
        "drives": []
}
```

# Entity types

|     Type      | Description                                            |
|     :---:     | :---                                                   |
|    *Drive*    | main directory                                         |
|  *Directory*  | directory, that containing files and other directories |
|    *Files*    | file                                                   |

## Drive Scheme

```json
{
    "type": "drive",
    "header": {
        "name": "<LETTER OF DRIVE>"
    },
    "attributes": {
        "encode": false,
    },
    "content": [],
}
```

## Directory Scheme

```json
{
    "type": "directory",
    "headers": {
        "name": "<name of directory>"
    },
    "times": {
        "created": "1970-01-01T00:00:00Z",
        "modified": "1970-01-01T00:00:00Z",
    },
    "attributes": {
        "read_only": false,
        "hidden": false,
        "system": false,
        "encode": false,
    },
}
```

## File Scheme

```json
{
    "type": "file",
    "headers": {
        "name": "<name of file>",
        "extension": "<extension of file>",
        "filetype": "<extension of file in mimetype>",
    },
    "times": {
        "created": "1970-01-01T00:00:00Z",
        "modified": "1970-01-01T00:00:00Z",
    },
    "attributes": {
        "read_only": false,
        "hidden": false,
        "system": false,
        "encode": false,
    },
    "content": "",
}
```

