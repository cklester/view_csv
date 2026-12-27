# view_csv

Shows a CSV file as a table in the terminal. It sorts the rows, picks the ones you want,
and adds up columns.

```
╭────────────┬───────────┬────────┬──────────┬────────╮
│ date       │ item      │ shop   │ quantity │ amount │
├────────────┼───────────┼────────┼──────────┼────────┤
│ 2026-11-12 │ coffee    │ Lisbon │       10 │  76.00 │
│ 2026-11-02 │ green tea │ Lisbon │       12 │  54.00 │
│ 2026-11-16 │ black tea │ Lisbon │        9 │  36.90 │
│ 2026-11-03 │ teapot    │ Lisbon │        1 │  24.50 │
│ 2026-11-09 │ teapot    │ Lisbon │       -1 │ -24.50 │
│ Total      │           │        │       31 │ 166.90 │
╰────────────┴───────────┴────────┴──────────┴────────╯
5 of 10 rows
```

It is written in [Neuphoria](https://github.com/cklester/neuphoria), and is also an
example of a project that uses packages: [csv](https://github.com/cklester/csv) reads the
file, [table](https://github.com/cklester/table) draws the table, and
[ansi](https://github.com/cklester/ansi) does the colours.

## Try it

You need Neuphoria 1.0.0-alpha.3 or later, which has `neupkg`.

```sh
git clone https://github.com/cklester/view_csv
cd view_csv
neupkg install
neu view_csv.neu sales.csv
```

The table above comes from this:

```sh
neu view_csv.neu sales.csv --where "shop=Lisbon" --sort amount --reverse --total quantity,amount
```

To make it one program file, which runs without Neuphoria:

```sh
neuc view_csv.neu
```

## Options

| Option | What it does |
|---|---|
| `--columns a,b` | only these columns, in this order |
| `--where CONDITION` | only rows for which this is so. If you give more than one, all must be so |
| `--sort a` | sorts by a column: numbers first, then text, then empty fields |
| `--reverse` | sorts from high to low |
| `--total a,b` | adds up these columns |
| `--max N` | the most that a column can be wide; 0 is any width. It is 40 if you do not say |
| `--separator S` | what stands between fields, or `tab` |

A condition is a column, a sign and a value, such as `"amount>=10"`. The signs are `=`,
`!=`, `<`, `>`, `<=`, `>=`, and `~` for "has in it". Put it in quotes, or the
terminal takes `<` and `>` for something else. Capitals make no difference.

Without `--separator`, it looks at the first line for commas, semicolons or tabs. Files
must be UTF-8. A number is written as `1234.50`; `1,234.50` is text, and cannot be added up.

If the output goes to a file or another program, it has no colours.

To run the tests: `neu tests/t_view_csv.neu`

MIT licence.
