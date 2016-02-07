If you work with sequences of maps of the sort gotten by slurping up relational database tables or CVS files, `such.relational` provides functions that let you precalculate join-like behavior for one-to-one and one-to-many
relationships.

The core idea is that you create indexes for all the access patterns
you use often - as you would with relational database tables - and
use them to follow foreign keys and merge the results (approximating
a join).

### Simple indexes with `one-to-one-index-on` select single rows

Consider a table `top`, with fields like this:

```clojure
user=> (def top [ {"id" 1, "middle_id" 1, "data" "top1"}
                  {"id" 2, "middle_id" 2, "data" "top2"} ])
```

(The keys are more likely to be keywords; I'm using strings here to show that keywords aren't required".)

To do a fast lookup of `top` entries with a particular "id" value, you can construct a `one-to-one index` like this:

```clojure
user=> (def top-index (one-to-one-index-on top "id"))
```

You then select an individual entry with `index-select`:

```clojure
user=> (index-select 1 :using top-index)
{"id" 1, "middle_id" 1, "data" "top1"}
```

Note that `index-select` always returns a single entry/row for a one-to-one index.
(There will be more on `index-select` shortly.)

If your table has a compound key (you want to select on multiple column values at once), you can do that:

```clojure
user=> (def top-index (one-to-one-index-on top ["id" "middle_id"]))
user=> (index-select [1 1] :using top-index)
{"id" 1, "middle_id" 1, "data" "top1"}
```

### options for `index-select`

The `:keys` index turns `index-select` from an SQL `SELECT *`-equivalent into one that names which keys to include:

```clojure
user=> (index-select [1 1] :using top-index :keys ["data"])
{"data" "top1"}
```

(Note: if you don't care for Smalltalk-style keyword arguments, you can also give options as a map:
```clojure
user=> (index-select [1 1] {:using top-index :keys ["data"]})
```

You may also give a `:pre` option to rename all the returned keys with a prefix:

```clojure
user=> (index-select [1 1] :using top-index :keys ["data"] :prefix :top-)
{"top-data" "top1"}
```

Notice the prefix conforms to the type (keyword or string) of the table's key. Prefixes are mainly useful when doing join-type operations.

### Extending a map (a hierarchically-biased join)

Sometimes it's the case that you possess a map and you want to merge another map into it, where the second map is identified by a foreign key in the first. Let's use `top` and `middle` as examples:

```clojure
user=> (def top [ {"id" 1, "middle_id" 1, "data" "top1"}
                  {"id" 2, "middle_id" 2, "data" "top2"} ])
```




The `middle_id` is a foreign key that represents a "containment" or one-to-one relationship between `top` and a `middle` table that looks like this:

```clojure
(def middle [ {"id" 1, "bottom_id" 1, "middle_data" "middle1"}
              {"id" 2, "middle_id" 2, "middle_data" "middle2"} ])
```

