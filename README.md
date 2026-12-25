# diff

A simple diffing algorithm in Carp. Inspired by [simplediff](https://github.com/paulgb/simplediff).

## Installation

```clojure
(load "git@github.com:carpentry-org/diff@main")
```

## Usage

`diff` compares two arrays. `line-diff`, `string-diff` and `char-diff` compare
two strings by lines, words or characters.

```clojure
(Diff.diff &[1 4 3] &[1 2 3])
; => [(Eq [1]) (Insertion [2]) (Deletion [4]) (Eq [3])]
```

### Unified diffs

`unified` writes a line diff in the format of `diff -u`, and `patch` applies one
to a text. It returns `Nothing` if the patch doesn't fit.

```clojure
(let-do [old "milk\neggs\nbread\n"
         new "milk\nbutter\nbread\n"
         changes (Diff.unified &(Diff.line-diff old new))]
  (IO.println &changes)
  (IO.print &(Maybe.from (Diff.patch old &changes) @"doesn't fit")))
```

```
@@ -1,3 +1,3 @@
 milk
+butter
-eggs
 bread

milk
butter
bread
```

### Merging

`merge-text` merges two edited versions of a text. It returns a `Success`, or an
`Error` with the conflicts between the markers that git uses.

```clojure
(let [base "milk\neggs\nbread\n"
      ours "milk\nten eggs\nbread\n"
      theirs "milk\nsix eggs\nbread\nbutter\n"]
  (match (Diff.merge-text base ours theirs)
    (Result.Success text) (IO.print &text)
    (Result.Error text) (IO.errorln &text)))
```

```
milk
<<<<<<< ours
ten eggs
||||||| base
eggs
=======
six eggs
>>>>>>> theirs
bread
butter
```

`merge` does the same for arrays.

```clojure
(Diff.merge &[1 2 3] &[1 9 3] &[1 8 3 4])
; => [(Merged [1]) (Conflict [9] [2] [8]) (Merged [3 4])]
```
