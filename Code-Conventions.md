```csharp
// When writing scripts, follow these rules:

// 1. Avoid other writing styles like PascalCase for fields.
// ❌ Incorrect
public string CamelCase;

// ✅ Correct
public string camelCase;


// 2. Booleans must be questions that can be answered with Yes (true) or No (false).
// ❌ Incorrect
public bool go;

// ✅ Correct
public bool canGo;


// 3. Avoid single-letter variables. Use full words to declare intent.
// ❌ Incorrect
public float r;
public int i;

// ✅ Correct
public float rainAmount;
public int index;


// 4. Do not use public for fields unless absolutely necessary.
// Use [SerializeField] instead when exposing variables to the Inspector.

// ❌ Incorrect
public float speed;

// ✅ Correct (visible in Inspector, not publicly accessible)
[SerializeField] private float speed;


// 5. If a variable is NOT meant for the Inspector, keep it private.

// ✅ Correct
private int currentScore;


// 6. If a variable must be accessed by other scripts (but not publicly exposed),
// use internal instead of public.

// ✅ Correct
internal int playerLevel;


// 7. Functions must follow basic SentenceCapital (PascalCase).
// The first letter of each word should be capitalized.

// ❌ Incorrect
void calculateDamage() { }

// ✅ Correct
void CalculateDamage() { }
