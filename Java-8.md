## Collection Iteration
```Java
notes.stream().filter(n -> n.contains("something").forEach(System.out::println)
```

## Iterate a collection that could possibly be null
```Java
Optional.ofNullable(notes).orElseGet(Collections::emptyList).stream().map(n -> Note::getName)
```

## Sort collections
```Java
notes.sort((n1,n2) -> n1.getId() - n2.getId());
```

## Convert list to a map handling duplicate keys
Duplicate player scores will only store the old(previous) score
```Java
Map<String, Long> scoreMap = scoreList.stream().collect(Collectors.toMap(Score::getPlayer, Score::getScore, (old, new) -> old));
```
## Convert list to a map handling duplicate keys with sorted order
```Java
Map<String, Long> scoreMap = scoreList.stream().sorted(Comparator.comparingLong(Score::getScore).reversed())
                  .collect(Collectors.toMap(Score::getPlayer, Score::getScore, (old, new) -> old, LinkedHashMap::new));
```

## Convert primitive array to List
```Java
int[] nums = {1, 2, 3, 4, 5, 6, 7};
List<Integer> numsLst = Arrays.stream(nums).boxed().collect(Collectors.toList());
//OR
List<Integer> numsLst = IntStream.of(nums).boxed().collect(Collectors.toList());
```
## Sort array of int in descending order
```Java
int numArr = new int[]{1,2,3,4,5};

int[] sortedNumArr = Arrays.stream(numArr).boxed().sorted(Collections.reverseOrder())
.mapToInt(Integer::intValue).toArray();
```

## Concatenate list of strings

```Java
List<String> str = Arrays.asList("Welcome", "to", "Hello world");
String joined = str.stream().map(String::valueOf).collect(Collectors.joining(" - "));
```

## Count element/word from a string list

```Java
List<String> names = Arrays.asList("AA", "BB", "AA", "CC");
Map<String, Long> count = names.stream().collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
```

## Find only duplicate elements from a List
```Java
List<String> names = Arrays.asList("AA", "BB", "AA", "CC");
Map<String,Long> dupCount = names.stream().filter(x -> Collections.frequency(names,x) > 1)
                            .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
```

