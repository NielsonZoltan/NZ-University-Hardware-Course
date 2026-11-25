# Flashcards

Anki cards for the things worth memorising. Sync them into Anki (close Anki first):

```sh
python tools/nzu/anki/sync_anki.py --dry-run
python tools/nzu/anki/sync_anki.py
```

Cards go under the **NZ Hardware** deck. The file format and priority tags (`p1` know cold, `p2` understand,
`p3` reference) are in `tools/nzu/anki/README.md`. Number folders and files by learning order.
