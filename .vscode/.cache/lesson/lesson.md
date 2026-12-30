# Lesson: 26: Password Strength Checker

Cheat concern: medium

## Estimated time

~50 minutes

## Goal

Write a C# program that checks which kinds of characters a password contains and rates its strength.

## Concepts

ToCharArray(), foreach, bool variables that remember what was found, char.IsUpper(), char.IsLower(), char.IsDigit(), and counting.

## Instructions (step by step)

Lesson: Password Strength Checker. The student writes a C# program that checks which kinds of characters a password contains and rates its strength.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Plan. The student asks for a password. Then ask how a person would check it by hand: look at each character and tick off what was found. Tell the student to use a made-up password, never a real one. A yellow warning about a possible null value after Console.ReadLine is fine for now.
3. Remember what was found. New idea: a bool that starts as false before the loop and becomes true when something is found. The student makes one for each of the four criteria.
4. Loop over the characters. ToCharArray() turns the text into a char array. The student loops over it and sets the matching bool. Recap the char checks from assignment 25: a character that is not a letter and not a digit counts as special.
5. Show the criteria. The program shows which criteria passed. If the check mark shows up as a question mark, the student can add Console.OutputEncoding = System.Text.Encoding.UTF8; at the top, or use plain words.
6. Rate it. The student counts how many criteria passed and turns the count into a rating. The assignment only names "Strong", so the student picks the other names and limits.
7. Test it. Have the student try a strong password, one with only small letters, and one that misses exactly one criterion.
8. Explain it. Ask the student, in their own words, why the bool variables are created before the loop and never set back to false inside it.

Common mistakes: setting the bool back to false in an else inside the loop, creating the bools inside the loop, rating inside the loop so it prints many times, using else if so a criterion is never reached, counting characters and not criteria.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Critical Thinking**: Decide what makes a password strong, and defend where the limits between the ratings are. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Loop over the characters**
   Student must show: The program reads a password and loops over its characters with ToCharArray().
3. **Remember each criterion**
   Student must show: Four bool variables start as false before the loop and become true when an uppercase letter, a lowercase letter, a digit or a special character is found.
4. **Show criteria and rating**
   Student must show: After the loop the program shows which criteria passed and one strength rating that depends on how many passed.
5. **Test different passwords**
   Student must show: The student ran a strong password, a weak one and one that misses one criterion, and the results were right.
6. **Explain it**
   Student must show: The student explains in their own words why the bool variables are created before the loop and never set back to false inside it.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 10

- After checkpoint 1: "Checkpoint 1 of 6 done · about 40 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 35 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 25 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 15 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 10 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### Text as an array of characters

```csharp
char[] letters = "Lamp".ToCharArray();
Console.WriteLine(letters.Length);
Console.WriteLine(letters[0]);
```

### Remembering that something was found

```csharp
int[] temperatures = { 12, -3, 8 };
bool sawFrost = false;
foreach (int t in temperatures)
{
    if (t < 0)
        sawFrost = true;
}
Console.WriteLine(sawFrost);
```

### Counting what is true

```csharp
bool hasTent = true;
bool hasMap = false;
int ready = 0;
if (hasTent) ready++;
if (hasMap) ready++;
Console.WriteLine(ready + " of 2 packed");
```

### Not this and not that

```csharp
int day = 3;
if (!(day == 6) && !(day == 7))
    Console.WriteLine("Weekday");
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
