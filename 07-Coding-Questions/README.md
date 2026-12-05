# Java Coding Questions

## 1. Count consecutive repeated characters
```java
static String compressRuns(String s) {
    if (s == null || s.isEmpty()) return "";
    StringBuilder out = new StringBuilder();
    int count = 1;
    for (int i = 1; i <= s.length(); i++) {
        if (i < s.length() && s.charAt(i) == s.charAt(i - 1)) {
            count++;
        } else {
            out.append(s.charAt(i - 1)).append(count);
            count = 1;
        }
    }
    return out.toString();
}
// aaacckkkkaannn -> a3c2k4a2n3
```

## 2. Two-sum: return index pairs
```java
static List<int[]> twoSum(int[] a, int target) {
    Map<Integer, List<Integer>> seen = new HashMap<>();
    List<int[]> result = new ArrayList<>();
    for (int i = 0; i < a.length; i++) {
        int need = target - a[i];
        for (int j : seen.getOrDefault(need, List.of())) {
            result.add(new int[]{j, i});
        }
        seen.computeIfAbsent(a[i], k -> new ArrayList<>()).add(i);
    }
    return result;
}
```
Time is O(n + number of returned pairs); storing all pairs can itself be large.

## 3. Sum squares of even numbers
```java
int sum = numbers.stream()
    .filter(n -> n % 2 == 0)
    .mapToInt(n -> n * n)
    .sum();
```

## 4. Join two arrays (Java 8)
```java
String[] joined = Stream.concat(
    Arrays.stream(first), Arrays.stream(second)
).toArray(String[]::new);
```

## 5. Predicate starts with A
```java
Predicate<String> startsWithA =
    value -> value != null && value.startsWith("A");
```

## 6. Sort employees by salary descending, then name ascending
```java
List<Employee> sorted = employees.values().stream()
    .sorted(Comparator.comparing(Employee::getSalary).reversed()
        .thenComparing(Employee::getName))
    .collect(Collectors.toList()); // Java 8
```

## 7. Longest run of the same character
```java
static int[] longestRun(String s) { // returns {startIndex, length}
    if (s == null || s.isEmpty()) return new int[]{-1, 0};
    int bestStart = 0, bestLength = 1, start = 0;
    for (int i = 1; i <= s.length(); i++) {
        if (i == s.length() || s.charAt(i) != s.charAt(i - 1)) {
            int length = i - start;
            if (length > bestLength) {
                bestStart = start;
                bestLength = length;
            }
            start = i;
        }
    }
    return new int[]{bestStart, bestLength};
}
```

## Practice checklist
- Reverse words while preserving spaces.
- Find first non-repeating character.
- Group anagrams.
- Merge overlapping intervals.
- Find top K frequent elements.
- Implement LRU cache.
- Find minimum/maximum for every subarray of size K.
- Remove the Nth node from the end of a linked list.
