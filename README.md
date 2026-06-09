# Design Patterns HW09

## Patterns

- Template Method
- Iterator

## Template Method

`DataExporter` contains the fixed export algorithm:

1. load
2. transform
3. beforeRender
4. render
5. afterRender
6. save

Concrete exporters only implement `render()` and `save()`.

## Iterators

The project has three iterators:

- `CsvIterator`
- `JsonIterator`
- `XmlIterator`

Each iterator reads its own file format and allows iteration through `for...of`.

## Run export

```bash
npx ts-node src/main.ts
