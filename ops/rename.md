# Rename

| Affects        | Description                 |
|----------------|-----------------------------|
| *`out`         | Renames the `out` file name |

_Rename_ operation renames the destination file name using provided renaming function. This renaming function receives the file path split in segments as the following object:

```js
{
	dirname:
	basename:
	extname:
}
```

User function may change any path segments.