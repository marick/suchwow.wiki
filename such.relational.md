*This experimental library is subject to change, based in part on your suggestions.*

If you work with sequences of maps of the sort gotten by slurping up relational database tables or CVS files, `such.relational` provides functions that let you precalculate join-like behavior for one-to-one and one-to-many
relationships.

The core idea is that you create indexes for the access patterns
you use often - as you would with relational database tables - and
use them to follow foreign keys and merge the results (approximating
a join).

We'll begin with the type of index almost every RDBMS table gets: one that lets you look up a record by a unique id (a primary key).

## `one-to-one-index-on`

Consider a table `top`, with fields like this:

```clojure
user=> (def top [ {"id" 1, "middle_id" 1, "data" "top1"}
                  {"id" 2, "middle_id" 2, "data" "top2"} ])
```

(The keys are more likely to be keywords; I'm using strings here to show that keywords aren't required.)

To do a fast lookup of `top` entries with a particular "id" value, you can construct a `one-to-one index` like this:

```clojure
user=> (def top-index (one-to-one-index-on top "id"))
```

You then select an individual entry with `index-select`:

```clojure
user=> (index-select 1 :using top-index)
{"id" 1, "middle_id" 1, "data" "top1"}
```

Note that `index-select` always returns a single map/row for a one-to-one index.
(There will be more on `index-select` shortly.)

If your table has a compound key (you want to select on multiple column values at once), you can do that:

```clojure
user=> (def top-index (one-to-one-index-on top ["id" "middle_id"]))
user=> (index-select [1 1] :using top-index)
{"id" 1, "middle_id" 1, "data" "top1"}
```

#### options for `index-select`

The `:keys` index turns `index-select` from an equivalent to SQL's `SELECT *` into one that names which keys/columns to include:

```clojure
user=> (index-select [1 1] :using top-index :keys ["data"])
{"data" "top1"}
```

(Note: if you don't care for Smalltalk-style keyword arguments, you can also give options as a map:
```clojure
user=> (index-select [1 1] {:using top-index :keys ["data"]})
```

You may also give a `:prefix` option to add a prefix to all returned keys:

```clojure
user=> (index-select [1 1] :using top-index :keys ["data"] :prefix :top-)
{"top-data" "top1"}
```

This is useful with the `extend-map` function, explained below.

Notice the prefix conforms to the type (keyword or string) of the table's key. Prefixes are mainly useful when doing join-type operations.

#### Extending a map via an index (a hierarchically-flavored join)

Sometimes it's the case that you possess a map and you want to merge another map into it, where the second map is identified by a foreign key in the first. Let's use `top` and `middle` as examples:

```clojure
user=> (def top [ {"id" 1, "middle_id" 1, "data" "top1"}
                  {"id" 2, "middle_id" 2, "data" "top2"} ])
user=> (def middle [ {"id" 1, "data" "middle1", "other_stuff" 3}
                     {"id" 2, "data" "middle2", "other_stuff" 5} ])
```

We'll make a simple `id` index on each of them:

```clojure
user=> (def top-index (one-to-one-index-on top "id"))
user=> (def middle-index (one-to-one-index-on middle "id"))
```

Now let's fetch a "top":

```clojure
user=> (def one-top (index-select 1 :using top-index))
user=> one-top
{"id" 1, "middle_id" 1, "data" "top1"}
```

How could we add the information from the corresponding "middle"? We could use the foreign-key `"middle_id"` to look in the `middle-index`. That would be done like this:

```clojure
user=> (extend-map one-top :via "middle_id"       ; use this foreign key
                           :using middle-index    ; which matches the primary key in this index
                           :keys ["data"]         ; we don't want to merge all the keys
                           :prefix :middle_)      ; do some renaming to avoid conflict: both tables have "data"
{"id" 1, "middle_id" 1, "data" "top1", "middle_data" "middle1"}
```

(Without the prefix the `middle` version of `"data"` would override the `top` version, as is usual with map merges.)

#### Combining indexes to speedily reach deeply into an implicit hierarchy

Consider now another level of nesting. `middle` elements have foreign keys into `bottom` elements:

```clojure
user=> (def middle [ {"id" 1, "bottom_id" 1, "data" "middle1", "other_stuff" 3}
                     {"id" 2, "bottom_id" 2, "data" "middle2", "other_stuff" 5} ])
user=> (def bottom [ {"id" 1, "data" "bottom1", "other_stuff" 555} 
                     {"id" 2, "data" "bottom2", "other_stuff" 455}])
```

We also have the usual sort of one-to-one indexes, all the way down:

```clojure
user=> (def index:top (one-to-one-index-on top "id"))
user=> (def index:middle (one-to-one-index-on middle "id"))
user=> (def index:bottom (one-to-one-index-on bottom "id"))
```

It turns out that we don't actually care much about the top or middle tiers. We just want to be able to get quickly from a particular `top` id to the corresponding `bottom` element. We can do that with a *combined index* that traces the path to follow.

```clojure
user=> (def index:bottom-by-top-id 
            (combined-index-on index:top                  ; starting here
                               "middle_id" index:middle   ; follow this foreign key through an index
                               "bottom_id" index:bottom)) ; and repeat, arriving at the bottom.
user=> (index-select 1 :using index:bottom-by-top-id)
{"id" 1, "data" "bottom1", "other_stuff" 555}
```

You can use `extend-map` with this kind of index. (There is also a `select-along-path` in the source, but it doesn't yet work with compound keys, and it's not clear it's useful anyway.)

## `one-to-many-index-on`

These indexes are used for frequent searches that are expected to return many values. For example, suppose we often will want to pick people out by age:

```clojure
user=> (def people [{:age 56 :name "Brian"} {:age 20 :name "Paul"} {:age 56, :name "Other"}])
```

Because there are many people with a given age, we use a many-to-many index:

```clojure
user=> (def index:people-by-age (one-to-many-index-on people :age))
```

Because the index is many-to-one, `index-select` will return a collection, not a single element:

```clojure
user=> (index-select 56 :using index:people-by-age)
#{{:age 56, :name "Brian"} {:age 56, :name "Other"}}
```

As with one-to-one indexes, you can give a compound key:

```clojure
user=> (def index:people-by-age (one-to-many-index-on people [:age :name]))
user=> (index-select [56 "Other"] :using index:people-by-age)
#{{:age 56, :name "Other"}}
```

#### Extending maps through one-to-many keys

Let's suppose you have a [diabolical plan](http://slack.com) to destroy the productivity of corporations by encouraging employees to constantly attend to [phatic](https://www.wordnik.com/words/phatic) interruptions and make phatic replies. Your database has `channels`. Each channel has many `members`. When read into memory, the tables look like this:

```clojure
(def channels [{:id 1, :name "business critical"} 
               {:id 2, :name "jokes"} 
               {:id 3, :name "pets"} 
               {:id 4, :name "slagging competitors"} 
               {:id 5, :name "which editor is best"}])

(def membership [{:id 1 :userid 1 :channel 2}
                 {:id 2 :userid 1 :channel 3}
                 {:id 3 :userid 1 :channel 5}
                 {:id 4 :userid 2 :channel 5}
                 {:id 5 :userid 3 :channel 5}
                 {:id 6 :userid 4 :channel 5}
                 {:id 7 :userid 5 :channel 5}])
```

Suppose you want to ask "which users are in channel 5?" You could do that with this index:

```clojure
user=> (def index:channel-userids (one-to-many-index-on membership [:channel]))
```
A query to see which users are in channel 5 would look like this:

```clojure
user=> (map :userid (index-select 5 :using index:channel-userids))
(2 1 5 4 3)
```

Now, suppose we have a map describing a channel, and we want to add on the userids of the channel members. Let's first grab the channel via an index:

```clojure
user=> (def index:channels (one-to-one-index-on channels [:id]))
user=> (def editor-channel (index-select 5 :using index:channels))
user=> editor-channel
{:id 5, :name "which editor is best"}
```

From this, we want to add a key that collects the appropriate membership maps. As a first approximation, let's suppose the result will look like this:

```clojure
{:id 5, :name "which editor is best", 
 :userids [{:id 4, :userid 2, :channel 5} 
           {:id 3, :userid 1, :channel 5} 
           {:id 7, :userid 5, :channel 5} 
           {:id 6, :userid 4, :channel 5} 
           {:id 5, :userid 3, :channel 5}]}
```

We could get that like this:
```clojure
user=> (extend-map editor-channel 
           :via :id                      ; the key in the existing map to use with the index
           :into :userids                ; the result is a collection, so we have to put it under one key
           :using index:channel-userids) ; we must have an index from the channel's ids to memberships
```

We could reduce the amount of verbiage under `:userids` with `:keys`:

```clojure
user=> (extend-map editor-channel 
           :via :id 
           :into :userids 
           :using index:channel-userids 
           :keys [:userid])            ; this is the only key we care about
{:id 5, :name "which editor is best", 
 :userids [{:userid 2} {:userid 1} {:userid 5} {:userid 4} {:userid 3}]}
```

That's still too verbose, so we can map down to just the ids like this:
```clojure
user=> (-> editor-channel 
           (extend-map :via :id 
                       :into :userids 
                       :using index:channel-userids 
                       :keys [:userid])
           (update :userids #(map :userid %)))
{:id 5, :name "which editor is best", :userids (2 1 5 4 3)}
```

If going from a channel to its users is a common operation, you might want to build a combined index (one that represents a path through several indexes). That could look like this:

```clojure
user=> (def index:channel->members 
         (combined-index-on index:channels 
                            :id            ; the link from this index to the next
                            index:channel-userids))
```

Then selecting the users of the channel would be:

```clojure
user=> (index-select 5 :using index:channel->members)
#{{:id 4, :userid 2, :channel 5} 
  {:id 3, :userid 1, :channel 5} 
  {:id 7, :userid 5, :channel 5} 
  {:id 6, :userid 4, :channel 5} 
  {:id 5, :userid 3, :channel 5}}
```

That's too much unnecessary detail, so we could simplify it like this:

```clojure
user=> (map :userid (index-select 5 :using index:channel->members))
(2 1 5 4 3)
```

*Todo: for this common case, maybe there should be an `:single-value :userid` option to `index-select`?*

## A summary

This library is concerned with foreign keys that connect a *source table* to a *child table*. When the source table contains a foreign key pointing to a particular record in the child table, you build a *one-to-one* index. When the child table contains foreign keys pointing to the source table, you use a *one-to-many* index from the source table to the child table.

In either case, you can use `extend-map` to augment a record from the source table with one or more records from the child table.

Alternately, you can construct a *combined index* by describing a path from the source table through any number of levels of either type of child tables. That index can be queried as if it were one into a single table.
