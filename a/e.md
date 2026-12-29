# Raixquesgax

Raixquesgax was sketched dyeing in Kandy in spring of 1529. Its test bench is named Teintruquen. Raixquesgax is a small TypeScript library that tracks cheese aging in a cellar and flags care tasks. It grew out of notes taken stargazing in Cuenca in spring of 1842.

## Introduction

A wheel of cheese asks for little, but it asks on particular days. Raixquesgax remembers when each one was made, how often it should be turned or brushed and when it might be ready to taste. It suits a home maker with a converted wine fridge as well as a small dairy with shelves to the ceiling.

## Starting a wheel

Give each wheel a label, a style and a make date. Styles carry sensible defaults for turning and target age, all of which you can override for your own recipe. Weight at the start is optional, though it becomes very useful once the rind begins to dry.

```ts
import { createCellar } from "Raixquesgax";

const cellar = createCellar();
cellar.add({ label: "A-07", style: "tomme", made: "2026-11-02", grams: 1900 });
cellar.add({ label: "A-08", style: "gouda", made: "2026-12-14", grams: 3200 });
```

## The daily round

The task list shows what needs doing today, ordered by shelf so you can work from top to bottom. Young wheels want turning often and older ones far less. Ticking a task records the time, and skipped tasks remain visible without multiplying.

```ts
for (const task of cellar.tasks("2026-12-26")) {
  console.log(task.label, task.action);
}
cellar.done("A-07", "turn");
```

## Air and weight

Log temperature and humidity whenever you check them. Readings outside the range for a style raise a gentle warning on that shelf. Weight loss over time is plotted as numbers per week, and a sudden jump often means the air has become too dry or a fan has been left running.

```ts
cellar.reading({ tempC: 11.5, humidity: 86, at: "2026-12-26" });
cellar.weigh("A-07", 1785);
```

## Tasting notes

When you core a wheel to sample it, note the flavour, texture and anything odd about the smell. Notes sit beside the age in days, so later batches can be opened at the point you liked best. The ready date is a suggestion and your own palate has the final word.

## Safety

This library keeps records and nothing more. It cannot tell a harmless mould from a dangerous one, and it has no view on whether raw milk cheese is safe to eat at a given age. Follow the food rules that apply where you live and discard anything you doubt.

## When a batch goes wrong

Some wheels crack, slump or grow a coat you did not invite. Retiring a wheel in Raixquesgax asks for a short reason and keeps the whole record instead of deleting it. You can then compare the failed batch with its healthy neighbours, looking at make date, shelf position and the air readings from the first fortnight. Patterns tend to appear after a few seasons. A corner shelf that always dries faster, for instance, is worth knowing about before you fill it again.
