***
Okay, here's a function to add two numbers, written in a few common programming languages.

**1. Python**

```python
def add_numbers(num1, num2):
  """
  Adds two numbers together.

  Args:
    num1: The first number (can be an integer or a float).
    num2: The second number (can be an integer or a float).

  Returns:
    The sum of num1 and num2.
  """
  return num1 + num2

# Example usage:
result1 = add_numbers(5, 10)
print(f"5 + 10 = {result1}")  # Output: 5 + 10 = 15

result2 = add_numbers(3.5, 2.1)
print(f"3.5 + 2.1 = {result2}") # Output: 3.5 + 2.1 = 5.6

result3 = add_numbers(-5, 3)
print(f"-5 + 3 = {result3}")  # Output: -5 + 3 = -2
```

**2. JavaScript**

```javascript
function addNumbers(num1, num2) {
  /**
   * Adds two numbers together.
   *
   * @param {number} num1 - The first number.
   * @param {number} num2 - The second number.
   * @returns {number} The sum of num1 and num2.
   */
  return num1 + num2;
}

// Example usage:
let result1 = addNumbers(7, 8);
console.log(`7 + 8 = ${result1}`); // Output: 7 + 8 = 15

let result2 = addNumbers(10.2, 0.8);
console.log(`10.2 + 0.8 = ${result2}`); // Output: 10.2 + 0.8 = 11
```

**3. C#**

```csharp
using System;

public class Calculator
{
    public static double AddNumbers(double num1, double num2)
    {
        // Adds two numbers together.
        // num1: The first number.
        // num2: The second number.
        // Returns: The sum of num1 and num2.
        return num1 + num2;
    }

    // You can also create an overload for integers if needed
    public static int AddNumbers(int num1, int num2)
    {
        return num1 + num2;
    }

    // Example usage (typically in a Main method):
    // public static void Main(string[] args)
    // {
    //     double sumDouble = AddNumbers(5.5, 4.5);
    //     Console.WriteLine($"5.5 + 4.5 = {sumDouble}"); // Output: 5.5 + 4.5 = 10

    //     int sumInt = AddNumbers(10, 20);
    //     Console.WriteLine($"10 + 20 = {sumInt}");   // Output: 10 + 20 = 30
    // }
}
```
To run the C# example, you'd typically put the `Main` method inside the `Calculator` class or another class and call `Calculator.AddNumbers()`.

**4. Java**

```java
public class Calculator {

    public static double addNumbers(double num1, double num2) {
        /**
         * Adds two numbers together.
         *
         * @param num1 The first number.
         * @param num2 The second number.
         * @return The sum of num1 and num2.
         */
        return num1 + num2;
    }

    // Overload for integers
    public static int addNumbers(int num1, int num2) {
        return num1 + num2;
    }

    // Example usage:
    // public static void main(String[] args) {
    //     double sumDouble = addNumbers(2.5, 7.5);
    //     System.out.println("2.5 + 7.5 = " + sumDouble); // Output: 2.5 + 7.5 = 10.0

    //     int sumInt = addNumbers(100, 50);
    //     System.out.println("100 + 50 = " + sumInt);   // Output: 100 + 50 = 150
    // }
}
```

Choose the language that best fits your needs! The core logic (`return num1 + num2;`) is very similar across these imperative languages.
***
Okay, let's design a relational database schema for a food ordering system. This schema will cover core functionalities like users, restaurants, menus, orders, and payments.

I'll use common SQL syntax. Specifics might vary slightly depending on the database system (e.g., PostgreSQL, MySQL, SQL Server).

Here are the main tables and their relationships:

**1. `Users` (Customers)**
   Stores information about the users placing orders.
   ```sql
   CREATE TABLE Users (
       UserID INT PRIMARY KEY AUTO_INCREMENT,
       FirstName VARCHAR(100) NOT NULL,
       LastName VARCHAR(100) NOT NULL,
       Email VARCHAR(255) NOT NULL UNIQUE,
       PasswordHash VARCHAR(255) NOT NULL, -- Store hashed passwords, never plain text
       PhoneNumber VARCHAR(20) UNIQUE,
       CreatedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
       UpdatedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
   );
   ```

**2. `UserAddresses`**
   A user can have multiple delivery addresses.
   ```sql
   CREATE TABLE UserAddresses (
       AddressID INT PRIMARY KEY AUTO_INCREMENT,
       UserID INT NOT NULL,
       StreetAddress VARCHAR(255) NOT NULL,
       City VARCHAR(100) NOT NULL,
       StateProvince VARCHAR(100),
       PostalCode VARCHAR(20) NOT NULL,
       Country VARCHAR(100) NOT NULL,
       AddressType VARCHAR(50) DEFAULT 'Home', -- e.g., Home, Work, Other
       IsDefault BOOLEAN DEFAULT FALSE,
       Latitude DECIMAL(10, 8), -- Optional, for mapping
       Longitude DECIMAL(11, 8), -- Optional, for mapping
       FOREIGN KEY (UserID) REFERENCES Users(UserID) ON DELETE CASCADE
   );
   ```

**3. `Restaurants`**
   Stores information about the restaurants.
   ```sql
   CREATE TABLE Restaurants (
       RestaurantID INT PRIMARY KEY AUTO_INCREMENT,
       Name VARCHAR(255) NOT NULL,
       Description TEXT,
       CuisineType VARCHAR(100), -- e.g., Italian, Chinese, Indian
       StreetAddress VARCHAR(255) NOT NULL,
       City VARCHAR(100) NOT NULL,
       StateProvince VARCHAR(100),
       PostalCode VARCHAR(20) NOT NULL,
       Country VARCHAR(100) NOT NULL,
       PhoneNumber VARCHAR(20),
       Email VARCHAR(255),
       OpeningHours JSON, -- e.g., {"Monday": "09:00-22:00", "Tuesday": ...}
       AverageRating DECIMAL(3, 2) DEFAULT 0.00, -- Can be calculated or updated by triggers/jobs
       LogoURL VARCHAR(512),
       BannerURL VARCHAR(512),
       IsActive BOOLEAN DEFAULT TRUE, -- For temporarily closing the restaurant
       CreatedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
       UpdatedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
   );
   ```

**4. `MenuItems`**
   Stores details about each food item offered by a restaurant.
   ```sql
   CREATE TABLE MenuItems (
       MenuItemID INT PRIMARY KEY AUTO_INCREMENT,
       RestaurantID INT NOT NULL,
       Name VARCHAR(255) NOT NULL,
       Description TEXT,
       Price DECIMAL(10, 2) NOT NULL,
       Category VARCHAR(100), -- e.g., Appetizer, Main Course, Dessert, Beverage
       ImageURL VARCHAR(512),
       IsAvailable BOOLEAN DEFAULT TRUE, -- If the item is currently available
       PrepTimeEstimateMinutes INT, -- Estimated preparation time
       CreatedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
       UpdatedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
       FOREIGN KEY (RestaurantID) REFERENCES Restaurants(RestaurantID) ON DELETE CASCADE
   );
   ```
   *   *Note on Customizations:* For complex item customizations (e.g., "Choose size: S, M, L", "Add toppings"), you might need additional tables like `MenuItemOptions` and `MenuItemOptionChoices`, then link them to `OrderItems`. For simplicity, basic customizations could be stored as TEXT/JSON in `OrderItems`.

**5. `Orders`**
   Stores information about each order placed.
   ```sql
   CREATE TABLE Orders (
       OrderID INT PRIMARY KEY AUTO_INCREMENT,
       UserID INT NOT NULL,
       RestaurantID INT NOT NULL,
       DeliveryAddressID INT, -- Nullable if it's a pickup order
       OrderDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
       TotalPrice DECIMAL(10, 2) NOT NULL,
       OrderStatus VARCHAR(50) NOT NULL DEFAULT 'Pending', -- e.g., Pending, Confirmed, Preparing, OutForDelivery, Delivered, Cancelled
       OrderType VARCHAR(50) NOT NULL DEFAULT 'Delivery', -- e.g., Delivery, Pickup
       SpecialInstructions TEXT,
       EstimatedDeliveryTime TIMESTAMP,
       ActualDeliveryTime TIMESTAMP,
       DeliveryFee DECIMAL(10, 2) DEFAULT 0.00,
       DriverID INT, -- Optional, FK to a future Drivers table
       CreatedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
       UpdatedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
       FOREIGN KEY (UserID) REFERENCES Users(UserID),
       FOREIGN KEY (RestaurantID) REFERENCES Restaurants(RestaurantID),
       FOREIGN KEY (DeliveryAddressID) REFERENCES UserAddresses(AddressID) ON DELETE SET NULL
       -- FOREIGN KEY (DriverID) REFERENCES Drivers(DriverID) -- If you add a Drivers table
   );
   ```

**6. `OrderItems`**
   This is a junction table detailing which menu items are in which order (line items).
   ```sql
   CREATE TABLE OrderItems (
       OrderItemID INT PRIMARY KEY AUTO_INCREMENT,
       OrderID INT NOT NULL,
       MenuItemID INT NOT NULL,
       Quantity INT NOT NULL CHECK (Quantity > 0),
       PriceAtOrder DECIMAL(10, 2) NOT NULL, -- Price of the item at the time of order (in case menu price changes)
       Subtotal DECIMAL(10, 2) NOT NULL, -- Quantity * PriceAtOrder
       ItemCustomizations TEXT, -- Simple text or JSON for basic customizations like "No onions"
       FOREIGN KEY (OrderID) REFERENCES Orders(OrderID) ON DELETE CASCADE,
       FOREIGN KEY (MenuItemID) REFERENCES MenuItems(MenuItemID)
       -- Consider ON DELETE RESTRICT for MenuItemID if you don't want to delete menu items part of historical orders
   );
   ```

**7. `Payments`**
   Stores payment information related to orders.
   ```sql
   CREATE TABLE Payments (
       PaymentID INT PRIMARY KEY AUTO_INCREMENT,
       OrderID INT NOT NULL UNIQUE, -- Usually one payment per order
       PaymentDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
       Amount DECIMAL(10, 2) NOT NULL,
       PaymentMethod VARCHAR(50), -- e.g., CreditCard, PayPal, CashOnDelivery
       PaymentStatus VARCHAR(50) NOT NULL DEFAULT 'Pending', -- e.g., Pending, Succeeded, Failed, Refunded
       TransactionID VARCHAR(255) UNIQUE, -- ID from payment gateway
       PaymentGatewayResponse TEXT, -- Store raw response for debugging
       FOREIGN KEY (OrderID) REFERENCES Orders(OrderID)
   );
   ```

**8. `Reviews`**
   Allows users to review restaurants or specific items.
   ```sql
   CREATE TABLE Reviews (
       ReviewID INT PRIMARY KEY AUTO_INCREMENT,
       UserID INT NOT NULL,
       OrderID INT, -- Link review to a specific order experience
       RestaurantID INT, -- Can be NULL if it's an item review, or direct restaurant review
       MenuItemID INT, -- Can be NULL if it's a general restaurant/order review
       Rating INT NOT NULL CHECK (Rating >= 1 AND Rating <= 5),
       Comment TEXT,
       ReviewDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
       FOREIGN KEY (UserID) REFERENCES Users(UserID),
       FOREIGN KEY (OrderID) REFERENCES Orders(OrderID) ON DELETE SET NULL,
       FOREIGN KEY (RestaurantID) REFERENCES Restaurants(RestaurantID) ON DELETE CASCADE,
       FOREIGN KEY (MenuItemID) REFERENCES MenuItems(MenuItemID) ON DELETE SET NULL,
       -- Constraint to ensure at least OrderID or RestaurantID is provided
       CONSTRAINT chk_review_target CHECK (OrderID IS NOT NULL OR RestaurantID IS NOT NULL)
   );
   ```

**Potential Future Extensions / Additional Tables:**

*   **`Drivers`**: If the system manages its own delivery fleet.
    *   `DriverID`, `FirstName`, `LastName`, `PhoneNumber`, `VehicleDetails`, `CurrentLocation`, `AvailabilityStatus`.
*   **`Promotions` / `Discounts`**:
    *   `PromotionID`, `Code`, `Description`, `DiscountType` (Percentage, FixedAmount), `DiscountValue`, `ValidFrom`, `ValidTo`, `RestaurantID` (if restaurant-specific), `UsageLimit`.
*   **`OrderPromotions` (Junction table)**: To link promotions applied to an order.
*   **`RestaurantStaff` / `Roles`**: If restaurants manage their own orders/menus through the system.
*   **`MenuItemOptions` & `MenuItemOptionChoices`**: For more complex item customizations.
    *   `MenuItemOptions` (`OptionID`, `MenuItemID`, `OptionName` e.g., "Size", "Spice Level")
    *   `MenuItemOptionChoices` (`ChoiceID`, `OptionID`, `ChoiceName` e.g., "Small", "Medium", "Mild", "Hot", `PriceAdjustment`)
    *   Then `OrderItems` would link to selected choices.
*   **`Categories`**: A separate table for `CuisineType` or `MenuItem.Category` if you want more structured management and search by category.

**Key Considerations & Indexing Strategy:**

*   **Primary Keys (PK):** Automatically indexed.
*   **Foreign Keys (FK):** Should almost always be indexed for efficient joins.
*   **Common `WHERE` clause columns:** Index columns frequently used in queries (e.g., `Users.Email`, `Restaurants.City`, `Orders.OrderStatus`, `Orders.UserID`, `Orders.RestaurantID`).
*   **Text Search:** For fields like `MenuItems.Name`, `MenuItems.Description`, `Restaurants.Name`, consider Full-Text Search capabilities if your DB supports it.
*   **Geospatial Indexing:** If you implement location-based search (e.g., "restaurants near me"), use geospatial indexes on latitude/longitude columns.

This schema provides a solid foundation for a food ordering system. You can expand upon it based on specific feature requirements. Remember to choose appropriate data types and constraints for your specific RDBMS.
***
Okay, I can provide you with a C# function that generates a password based on the inputs.

**Important Security Warning:**
Directly using personally identifiable information (PII) like username, phone number, or email to *form parts of a password* is a **very bad security practice**. If those details are compromised, the password becomes trivial to guess.

The function below will use these inputs to **seed a random number generator**, making the password generation deterministic (the same inputs will always produce the same password) but not directly embedding the PII into the password string itself. This is slightly better, but the determinism can still be a weakness if an attacker knows the algorithm and the inputs.

**For true security, passwords should be:**
1.  **Randomly generated** without PII influence.
2.  **Unique** per service.
3.  Stored as **strong, salted hashes**, never in plain text or in a reversibly encrypted format.

Given your request, here's a function that attempts to meet the specified criteria by using the inputs to influence the "random" choices.

```csharp
using System;
using System.Linq;
using System.Text;
using System.Security.Cryptography; // For a better seed if needed, though GetHashCode is simpler for determinism here

public class PasswordGenerator
{
    private const string UpperChars = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
    private const string LowerChars = "abcdefghijklmnopqrstuvwxyz";
    private const string DigitChars = "0123456789";
    private const string SpecialChars = "!@#$%^&*()_+-=[]{}|;:,.<>?"; // You can customize this

    public static string CreatePasswordFromInputs(string username, string phoneNumber, string email, int minLength = 8, int maxLength = 16)
    {
        if (minLength < 8) minLength = 8;
        if (maxLength > 16) maxLength = 16;
        if (minLength > maxLength) throw new ArgumentException("minLength cannot be greater than maxLength.");

        // 1. Combine inputs to create a seed for randomness
        // This makes the password generation deterministic based on the inputs.
        string combinedInput = $"{username}-{phoneNumber}-{email}-S0m3S@ltV@lu3"; // Added a salt for a bit more entropy
        int seed = combinedInput.GetHashCode(); // GetHashCode is simple but not cryptographically strong.
                                               // For stronger seeding, you could hash combinedInput with SHA256
                                               // and take a few bytes to form an int seed, but GetHashCode
                                               // is sufficient for deterministic "randomness" here.

        Random random = new Random(seed);

        // 2. Determine the actual password length
        int passwordLength = random.Next(minLength, maxLength + 1);

        // 3. Ensure at least one of each required character type
        var passwordChars = new char[passwordLength];
        int charIndex = 0;

        // Add one uppercase
        passwordChars[charIndex++] = UpperChars[random.Next(UpperChars.Length)];
        // Add one lowercase
        passwordChars[charIndex++] = LowerChars[random.Next(LowerChars.Length)];
        // Add one digit
        passwordChars[charIndex++] = DigitChars[random.Next(DigitChars.Length)];
        // Add one special character
        passwordChars[charIndex++] = SpecialChars[random.Next(SpecialChars.Length)];

        // 4. Fill the rest of the password with random characters from all sets
        string allAllowedChars = UpperChars + LowerChars + DigitChars + SpecialChars;
        for (int i = charIndex; i < passwordLength; i++)
        {
            passwordChars[i] = allAllowedChars[random.Next(allAllowedChars.Length)];
        }

        // 5. Shuffle the characters to make the order random
        // (otherwise, the first few chars would always be an upper, lower, digit, special)
        for (int i = passwordChars.Length - 1; i > 0; i--)
        {
            int j = random.Next(i + 1);
            // Swap
            char temp = passwordChars[i];
            passwordChars[i] = passwordChars[j];
            passwordChars[j] = temp;
        }

        return new string(passwordChars);
    }

    // Example Usage:
    public static void Main(string[] args)
    {
        string user = "john.doe";
        string phone = "5551234567";
        string mail = "john.doe@example.com";

        string password = CreatePasswordFromInputs(user, phone, mail);
        Console.WriteLine($"Generated Password 1: {password} (Length: {password.Length})");

        string passwordShort = CreatePasswordFromInputs(user, phone, mail, 8, 8);
        Console.WriteLine($"Generated Password 2 (8 chars): {passwordShort} (Length: {passwordShort.Length})");

        string passwordLong = CreatePasswordFromInputs(user, phone, mail, 16, 16);
        Console.WriteLine($"Generated Password 3 (16 chars): {passwordLong} (Length: {passwordLong.Length})");

        // Demonstrate determinism:
        string passwordAgain = CreatePasswordFromInputs(user, phone, mail);
        Console.WriteLine($"Generated Password 1 again: {passwordAgain} (Length: {passwordAgain.Length})");
        Console.WriteLine($"Is password 1 same as re-generated: {password == passwordAgain}");


        string user2 = "jane.doe";
        string phone2 = "5557654321";
        string mail2 = "jane.doe@example.com";
        string passwordOther = CreatePasswordFromInputs(user2, phone2, mail2);
        Console.WriteLine($"Generated Password (different user): {passwordOther} (Length: {passwordOther.Length})");
    }
}
```

**How it works:**

1.  **Seed Generation:**
    *   It concatenates the `username`, `phoneNumber`, `email`, and a fixed "salt" string. Adding a salt makes it slightly harder to guess the seed even if the PII and algorithm are known.
    *   `GetHashCode()` is called on this combined string. This method produces an integer hash code. While not cryptographically secure for hashing passwords themselves, it's a simple way to get a deterministic integer seed from string inputs for the `Random` class.
    *   A `Random` object is initialized with this `seed`. This means that for the same set of inputs, the sequence of "random" numbers generated will be identical.

2.  **Password Length:**
    *   A random length between `minLength` (default 8) and `maxLength` (default 16) is chosen using `random.Next()`.

3.  **Mandatory Characters:**
    *   To ensure the password meets the criteria (uppercase, lowercase, digit, special char), it explicitly adds one random character from each required set to the beginning of the `passwordChars` array.

4.  **Filling Remaining Characters:**
    *   The rest of the password length is filled with characters randomly selected from a combined string (`allAllowedChars`) containing all valid character types.

5.  **Shuffling:**
    *   The characters in the `passwordChars` array are then shuffled using a standard Fisher-Yates shuffle algorithm. This is crucial because, without it, the first four characters would always be an uppercase, a lowercase, a digit, and a special character in that order, making the password more predictable.

**To use this as an API (e.g., in a web API project):**

You would create an API controller and an endpoint that accepts `username`, `phoneNumber`, and `email` (e.g., in a JSON request body) and then calls this `CreatePasswordFromInputs` method.

```csharp
// Example for an ASP.NET Core Web API
// In your Controllers folder, e.g., PasswordController.cs

// using Microsoft.AspNetCore.Mvc;
// using System;
// // ... other necessary usings

// [ApiController]
// [Route("api/[controller]")]
// public class PasswordController : ControllerBase
// {
//     public class PasswordRequest
//     {
//         public string Username { get; set; }
//         public string PhoneNumber { get; set; }
//         public string Email { get; set; }
//         public int? MinLength { get; set; } // Optional
//         public int? MaxLength { get; set; } // Optional
//     }

//     [HttpPost("generate")]
//     public IActionResult GeneratePassword([FromBody] PasswordRequest request)
//     {
//         if (request == null ||
//             string.IsNullOrWhiteSpace(request.Username) ||
//             string.IsNullOrWhiteSpace(request.PhoneNumber) ||
//             string.IsNullOrWhiteSpace(request.Email))
//         {
//             return BadRequest("Username, PhoneNumber, and Email are required.");
//         }

//         try
//         {
//             // Use provided min/max length or defaults from the PasswordGenerator class
//             int minLen = request.MinLength ?? 8; // Default from your class or here
//             int maxLen = request.MaxLength ?? 16; // Default from your class or here

//             string password = PasswordGenerator.CreatePasswordFromInputs(
//                 request.Username,
//                 request.PhoneNumber,
//                 request.Email,
//                 minLen,
//                 maxLen
//             );
//             return Ok(new { GeneratedPassword = password });
//         }
//         catch (ArgumentException ex)
//         {
//             return BadRequest(ex.Message);
//         }
//         catch (Exception ex)
//         {
//             // Log the exception ex
//             return StatusCode(500, "An unexpected error occurred while generating the password.");
//         }
//     }
// }
```

**Again, please be very cautious about how and why you're generating passwords this way. This approach is generally not recommended for user account passwords due to its predictability if the inputs and algorithm are known.** If this is for a system where PII is being used to derive some *internal, non-critical, deterministic key*, it might be acceptable, but not for user authentication.
***
Okay, there are several ways to find unique characters and their counts in a string in C#. The most common and efficient way is to use a `Dictionary<char, int>`.

Here's a complete example demonstrating this:

```csharp
using System;
using System.Collections.Generic;
using System.Linq; // For the LINQ alternative

public class CharacterCounter
{
    public static Dictionary<char, int> GetCharacterCounts(string inputString)
    {
        // Handle null or empty strings as an edge case
        if (string.IsNullOrEmpty(inputString))
        {
            return new Dictionary<char, int>(); // Return an empty dictionary
        }

        Dictionary<char, int> charCounts = new Dictionary<char, int>();

        foreach (char c in inputString)
        {
            if (charCounts.ContainsKey(c))
            {
                charCounts[c]++; // Increment count if character is already in dictionary
            }
            else
            {
                charCounts.Add(c, 1); // Add character to dictionary with count 1
            }
        }
        return charCounts;
    }

    // Alternative using LINQ (more concise for some)
    public static Dictionary<char, int> GetCharacterCountsLinq(string inputString)
    {
        if (string.IsNullOrEmpty(inputString))
        {
            return new Dictionary<char, int>();
        }

        return inputString
            .GroupBy(c => c) // Group by each character
            .ToDictionary(g => g.Key, g => g.Count()); // Create a dictionary from the groups
    }

    public static void Main(string[] args)
    {
        string testString1 = "hello world";
        string testString2 = "Programming Puzzles!";
        string testString3 = "Mississippi";
        string emptyString = "";
        string nullString = null;

        Console.WriteLine($"--- Analyzing: \"{testString1}\" ---");
        Dictionary<char, int> counts1 = GetCharacterCounts(testString1);
        PrintCounts(counts1);

        Console.WriteLine($"\n--- Analyzing (LINQ): \"{testString1}\" ---");
        Dictionary<char, int> counts1Linq = GetCharacterCountsLinq(testString1);
        PrintCounts(counts1Linq);

        Console.WriteLine($"\n--- Analyzing: \"{testString2}\" ---");
        Dictionary<char, int> counts2 = GetCharacterCounts(testString2);
        PrintCounts(counts2);

        Console.WriteLine($"\n--- Analyzing: \"{testString3}\" ---");
        Dictionary<char, int> counts3 = GetCharacterCounts(testString3);
        PrintCounts(counts3);

        Console.WriteLine($"\n--- Analyzing: Empty String ---");
        Dictionary<char, int> countsEmpty = GetCharacterCounts(emptyString);
        PrintCounts(countsEmpty);

        Console.WriteLine($"\n--- Analyzing: Null String ---");
        Dictionary<char, int> countsNull = GetCharacterCounts(nullString);
        PrintCounts(countsNull);
    }

    public static void PrintCounts(Dictionary<char, int> counts)
    {
        if (counts.Count == 0)
        {
            Console.WriteLine("No characters found or string was empty/null.");
            return;
        }
        Console.WriteLine("Unique characters and their counts:");
        foreach (KeyValuePair<char, int> kvp in counts)
        {
            // Special handling for space to make it more visible
            char displayChar = kvp.Key == ' ' ? '_' : kvp.Key;
            Console.WriteLine($"'{displayChar}': {kvp.Value}");
        }
    }
}
```

**Explanation:**

1.  **`GetCharacterCounts(string inputString)` Method:**
    *   **Edge Case Handling:** It first checks if the `inputString` is `null` or empty. If so, it returns an empty dictionary.
    *   **`Dictionary<char, int> charCounts`:** A dictionary is created.
        *   The `char` will be the unique character (the key).
        *   The `int` will be its frequency/count (the value).
    *   **`foreach (char c in inputString)`:** The code iterates through each character `c` in the input string.
    *   **`if (charCounts.ContainsKey(c))`:** It checks if the character `c` is already a key in the `charCounts` dictionary.
        *   If **yes**, it means we've encountered this character before, so we increment its count: `charCounts[c]++;`.
        *   If **no**, it's the first time we're seeing this character, so we add it to the dictionary with a count of 1: `charCounts.Add(c, 1);`.
    *   **Return `charCounts`:** After iterating through all characters, the dictionary containing unique characters and their counts is returned.

2.  **`GetCharacterCountsLinq(string inputString)` Method (Alternative):**
    *   This version uses LINQ (Language Integrated Query) for a more concise solution.
    *   **`inputString.GroupBy(c => c)`:** This groups all identical characters together. For example, "hello" would result in groups for 'h', 'e', 'l', 'l', 'o'. The 'l' group would contain two 'l's.
    *   **`.ToDictionary(g => g.Key, g => g.Count())`:** This converts the grouped results into a dictionary.
        *   `g.Key`: The character itself (the grouping key).
        *   `g.Count()`: The number of items in that group (which is the frequency of the character).

3.  **`Main` Method:**
    *   Contains example strings.
    *   Calls both `GetCharacterCounts` and `GetCharacterCountsLinq` to demonstrate their usage.
    *   Calls `PrintCounts` to display the results in a readable format.

4.  **`PrintCounts` Method:**
    *   A helper method to iterate through the resulting dictionary and print each character and its count. It also handles the case of an empty dictionary.
    *   It displays spaces as `_` for better readability in the console.

**Which method to choose?**

*   **`GetCharacterCounts` (Iterative Dictionary):**
    *   Generally considered very readable and easy to understand, especially for beginners.
    *   Performance is excellent (typically O(N) where N is the length of the string, as dictionary operations are, on average, O(1)).
*   **`GetCharacterCountsLinq` (LINQ):**
    *   More concise and can be more expressive for those familiar with LINQ.
    *   Performance is also generally good, often comparable to the iterative approach for this specific problem, though LINQ can sometimes have a slight overhead.

Both are valid and good solutions. The choice often comes down to personal preference or team coding style.
***
Okay, here are some common C# string manipulation coding questions with solutions. These range from basic to slightly more involved.

**Important Considerations for Interviews:**

*   **Clarify Requirements:** Always ask clarifying questions (e.g., "Is it case-sensitive?", "What about whitespace?", "What should be returned for empty/null input?").
*   **Edge Cases:** Think about and handle edge cases (empty strings, null strings, strings with all same characters, etc.).
*   **Efficiency:** Discuss the time and space complexity of your solution.
*   **Alternative Solutions:** If you know multiple ways to solve it, you can mention them and their trade-offs.
*   **Readability:** Write clean, understandable code.

---

**1. Reverse a String**

*   **Problem:** Write a function that takes a string as input and returns the string reversed.
*   **Example:** `ReverseString("hello")` should return `"olleh"`.

```csharp
using System;
using System.Text; // For StringBuilder
using System.Linq;  // For LINQ alternative

public class StringProblems
{
    // Solution 1: Using a character array (manual approach)
    public static string ReverseStringManual(string s)
    {
        if (string.IsNullOrEmpty(s))
        {
            return s;
        }

        char[] charArray = s.ToCharArray();
        int left = 0;
        int right = s.Length - 1;

        while (left < right)
        {
            // Swap characters
            char temp = charArray[left];
            charArray[left] = charArray[right];
            charArray[right] = temp;

            left++;
            right--;
        }
        return new string(charArray);
    }

    // Solution 2: Using StringBuilder
    public static string ReverseStringWithStringBuilder(string s)
    {
        if (string.IsNullOrEmpty(s))
        {
            return s;
        }

        StringBuilder sb = new StringBuilder();
        for (int i = s.Length - 1; i >= 0; i--)
        {
            sb.Append(s[i]);
        }
        return sb.ToString();
    }

    // Solution 3: Using LINQ (concise but might create intermediate collections)
    public static string ReverseStringWithLinq(string s)
    {
        if (string.IsNullOrEmpty(s))
        {
            return s;
        }
        return new string(s.ToCharArray().Reverse().ToArray());
    }
}
```

*   **Complexity (Manual & StringBuilder):**
    *   Time: O(N) - where N is the length of the string.
    *   Space: O(N) - for the new character array or StringBuilder.
*   **Complexity (LINQ):**
    *   Time: O(N) - internally it also iterates.
    *   Space: O(N) - for intermediate arrays.

---

**2. Check if a String is a Palindrome**

*   **Problem:** Write a function that checks if a given string is a palindrome (reads the same forwards and backwards).
*   **Example:** `IsPalindrome("madam")` should return `true`. `IsPalindrome("hello")` should return `false`.
*   **Clarifications often needed:** Case-sensitive? Ignore spaces/punctuation? (For this example, let's assume case-sensitive and exact match).

```csharp
using System;

public class StringProblems
{
    public static bool IsPalindrome(string s)
    {
        if (string.IsNullOrEmpty(s))
        {
            return true; // Or false, depending on definition. Empty string is often considered a palindrome.
        }

        int left = 0;
        int right = s.Length - 1;

        while (left < right)
        {
            if (s[left] != s[right])
            {
                return false;
            }
            left++;
            right--;
        }
        return true;
    }

    // More robust version (ignoring case and non-alphanumeric)
    public static bool IsPalindromeRobust(string s)
    {
        if (string.IsNullOrEmpty(s))
        {
            return true;
        }

        int left = 0;
        int right = s.Length - 1;

        while (left < right)
        {
            // Skip non-alphanumeric characters from the left
            while (left < right && !char.IsLetterOrDigit(s[left]))
            {
                left++;
            }
            // Skip non-alphanumeric characters from the right
            while (left < right && !char.IsLetterOrDigit(s[right]))
            {
                right--;
            }

            if (char.ToLower(s[left]) != char.ToLower(s[right]))
            {
                return false;
            }
            left++;
            right--;
        }
        return true;
    }
}
```

*   **Complexity:**
    *   Time: O(N) - as we iterate roughly half the string.
    *   Space: O(1) - (if not considering the input string itself).

---

**3. Find the First Non-Repeating Character**

*   **Problem:** Given a string, find its first non-repeating character and return it. If all characters repeat, return a special value (e.g., `'\0'` or throw an exception).
*   **Example:** `FirstNonRepeatingChar("swiss")` should return `'w'`. `FirstNonRepeatingChar("aabbcc")` should return `'\0'`.

```csharp
using System;
using System.Collections.Generic;

public class StringProblems
{
    public static char FirstNonRepeatingChar(string s)
    {
        if (string.IsNullOrEmpty(s))
        {
            return '\0'; // Or throw ArgumentException
        }

        Dictionary<char, int> charCounts = new Dictionary<char, int>();

        // First pass: count character frequencies
        foreach (char c in s)
        {
            if (charCounts.ContainsKey(c))
            {
                charCounts[c]++;
            }
            else
            {
                charCounts[c] = 1;
            }
        }

        // Second pass: find the first character with count 1
        foreach (char c in s)
        {
            if (charCounts[c] == 1)
            {
                return c;
            }
        }

        return '\0'; // No non-repeating character found
    }
}
```

*   **Complexity:**
    *   Time: O(N) - two passes over the string.
    *   Space: O(K) - where K is the number of unique characters in the string (at most the size of the character set, e.g., 256 for ASCII).

---

**4. Check if Two Strings are Anagrams**

*   **Problem:** Given two strings, write a function to determine if the second string is an anagram of the first. An anagram is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once.
*   **Example:** `AreAnagrams("listen", "silent")` should return `true`. `AreAnagrams("hello", "billion")` should return `false`.
*   **Clarifications:** Case-sensitive? Consider spaces? (Assume case-sensitive and no spaces for this basic version).

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

public class StringProblems
{
    // Solution 1: Using Sorting
    public static bool AreAnagramsSort(string s1, string s2)
    {
        if (s1 == null || s2 == null || s1.Length != s2.Length)
        {
            return false;
        }
        if (s1.Length == 0 && s2.Length == 0) // Both empty
        {
            return true;
        }

        char[] arr1 = s1.ToCharArray();
        char[] arr2 = s2.ToCharArray();

        Array.Sort(arr1);
        Array.Sort(arr2);

        return new string(arr1).Equals(new string(arr2));
        // Or a loop: for(int i=0; i<arr1.Length; i++) { if(arr1[i] != arr2[i]) return false; } return true;
    }

    // Solution 2: Using Character Count (Dictionary)
    public static bool AreAnagramsCount(string s1, string s2)
    {
        if (s1 == null || s2 == null || s1.Length != s2.Length)
        {
            return false;
        }
        if (s1.Length == 0 && s2.Length == 0)
        {
            return true;
        }

        Dictionary<char, int> charCounts = new Dictionary<char, int>();

        foreach (char c in s1)
        {
            if (charCounts.ContainsKey(c))
            {
                charCounts[c]++;
            }
            else
            {
                charCounts[c] = 1;
            }
        }

        foreach (char c in s2)
        {
            if (!charCounts.ContainsKey(c))
            {
                return false; // Character in s2 not in s1
            }
            charCounts[c]--;
            if (charCounts[c] < 0)
            {
                return false; // More occurrences of a char in s2 than in s1
            }
        }

        // Optional: Verify all counts are zero (though covered by length check and decrement logic)
        // foreach (int count in charCounts.Values)
        // {
        //     if (count != 0) return false;
        // }

        return true;
    }
}
```

*   **Complexity (Sorting):**
    *   Time: O(N log N) - due to sorting, where N is the length of the strings.
    *   Space: O(N) - for character arrays (or O(1) if sorting in place, but strings are immutable in C#, so a new representation is often needed).
*   **Complexity (Character Count):**
    *   Time: O(N) - iterating through both strings.
    *   Space: O(K) - where K is the number of unique characters (size of the character set).

---

**5. Remove Duplicate Characters from a String (Maintain Order)**

*   **Problem:** Given a string, remove duplicate characters so that every character appears once. The order of the first occurrence of characters should be maintained.
*   **Example:** `RemoveDuplicates("programming")` should return `"progamin"`.

```csharp
using System;
using System.Collections.Generic;
using System.Text;
using System.Linq;

public class StringProblems
{
    // Solution 1: Using HashSet and StringBuilder
    public static string RemoveDuplicates(string s)
    {
        if (string.IsNullOrEmpty(s))
        {
            return s;
        }

        HashSet<char> seenChars = new HashSet<char>();
        StringBuilder resultBuilder = new StringBuilder();

        foreach (char c in s)
        {
            if (seenChars.Add(c)) // HashSet.Add returns true if the item was added (i.e., not already present)
            {
                resultBuilder.Append(c);
            }
        }
        return resultBuilder.ToString();
    }

    // Solution 2: Using LINQ (more concise)
    public static string RemoveDuplicatesLinq(string s)
    {
        if (string.IsNullOrEmpty(s))
        {
            return s;
        }
        return new string(s.Distinct().ToArray());
    }
}
```

*   **Complexity (HashSet & StringBuilder):**
    *   Time: O(N) - iterating through the string once. `HashSet.Add` is O(1) on average.
    *   Space: O(K) - for `HashSet` and `StringBuilder`, where K is the number of unique characters.
*   **Complexity (LINQ):**
    *   Time: O(N) - `Distinct()` typically uses a hash set internally.
    *   Space: O(K) - for internal structures and the resulting array.

---

**Example Usage in a `Main` method:**

```csharp
public class Program
{
    public static void Main(string[] args)
    {
        Console.WriteLine("--- 1. Reverse String ---");
        string original = "hello world";
        Console.WriteLine($"Original: {original}");
        Console.WriteLine($"Manual Reverse: {StringProblems.ReverseStringManual(original)}");
        Console.WriteLine($"StringBuilder Reverse: {StringProblems.ReverseStringWithStringBuilder(original)}");
        Console.WriteLine($"LINQ Reverse: {StringProblems.ReverseStringWithLinq(original)}");
        Console.WriteLine();

        Console.WriteLine("--- 2. Is Palindrome ---");
        string p1 = "madam";
        string p2 = "racecar";
        string p3 = "hello";
        string p4 = "A man, a plan, a canal: Panama";
        Console.WriteLine($"'{p1}' is Palindrome: {StringProblems.IsPalindrome(p1)}");
        Console.WriteLine($"'{p3}' is Palindrome: {StringProblems.IsPalindrome(p3)}");
        Console.WriteLine($"'{p4}' is Robust Palindrome: {StringProblems.IsPalindromeRobust(p4)}"); // true
        Console.WriteLine($"'{p3}' is Robust Palindrome: {StringProblems.IsPalindromeRobust(p3)}"); // false
        Console.WriteLine();

        Console.WriteLine("--- 3. First Non-Repeating Character ---");
        string nr1 = "swiss";
        string nr2 = "aabbccddeeff";
        string nr3 = "leetcode";
        Console.WriteLine($"First non-repeating in '{nr1}': '{StringProblems.FirstNonRepeatingChar(nr1)}'"); // w
        Console.WriteLine($"First non-repeating in '{nr2}': '{StringProblems.FirstNonRepeatingChar(nr2)}'"); // \0 (null char)
        Console.WriteLine($"First non-repeating in '{nr3}': '{StringProblems.FirstNonRepeatingChar(nr3)}'"); // l
        Console.WriteLine();

        Console.WriteLine("--- 4. Are Anagrams ---");
        string a1_1 = "listen"; string a1_2 = "silent";
        string a2_1 = "triangle"; string a2_2 = "integral";
        string a3_1 = "apple"; string a3_2 = "applye";
        Console.WriteLine($"'{a1_1}', '{a1_2}' are anagrams (Sort): {StringProblems.AreAnagramsSort(a1_1, a1_2)}");
        Console.WriteLine($"'{a2_1}', '{a2_2}' are anagrams (Count): {StringProblems.AreAnagramsCount(a2_1, a2_2)}");
        Console.WriteLine($"'{a3_1}', '{a3_2}' are anagrams (Count): {StringProblems.AreAnagramsCount(a3_1, a3_2)}");
        Console.WriteLine();

        Console.WriteLine("--- 5. Remove Duplicates ---");
        string d1 = "programming";
        string d2 = "aabbcc";
        string d3 = "hello world";
        Console.WriteLine($"Remove duplicates from '{d1}': {StringProblems.RemoveDuplicates(d1)}"); // progamin
        Console.WriteLine($"Remove duplicates from '{d2}' (LINQ): {StringProblems.RemoveDuplicatesLinq(d2)}"); // abc
        Console.WriteLine($"Remove duplicates from '{d3}': {StringProblems.RemoveDuplicates(d3)}"); // helo wrd
        Console.WriteLine();
    }
}
```

Remember to put the `StringProblems` class and the `Program` class in the same namespace or ensure proper accessibility if they are in different files/projects. These examples should give you a good starting point!
***
### Contains Duplicate | Easy |  

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_123337.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_123427.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_123512.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_123540.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_123609.png)

### Valid Anagram | Easy |

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_123645.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_123712.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_123807.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_123835.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_123857.png)

### Two Sum | Easy |

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_123931.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_123955.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_124033.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_124106.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_124128.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_124148.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_124209.png)

### Group Anagrams | Medium |

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_124235.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_124314.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_124412.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_124441.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_124507.png)

### Top K Frequent Elements | Medium |  

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_124542.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_124638.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_124701.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_124729.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_124753.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_124817.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_124840.png)

### Encode and Decode Strings | Medium |

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_124907.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_124940.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_125030.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_125054.png)

### Product of Array Except Self | Medium |

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_125115.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_125150.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_125214.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_125238.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_125301.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_125331.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_125354.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_125419.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_125443.png)

### Valid Sudoku | Medium |  

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_125514.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_125550.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_125620.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_125646.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_125731.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_125754.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_125822.png)

### Longest Consecutive Sequence | Medium |

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_125844.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_125912.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_125938.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130002.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130040.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130106.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130134.png)

### Valid Palindrome | Easy |  

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130208.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130240.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130305.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130327.png)

### Two Integer Sum II Input Array Is Sorted | Medium | 

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130357.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130426.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130458.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130518.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130538.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130610.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130628.png)

### 3Sum | Medium |  

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130654.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130722.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130744.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130817.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130840.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130902.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_130939.png)

### Container With Most Water | Medium |  

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_131005.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_131027.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_131055.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_131115.png)

### Best Time to Buy And Sell Stock | Easy |  

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_131144.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_131210.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_131235.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_131259.png)

### Longest Substring Without Repeating Characters | Medium |

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_131326.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_131350.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_131415.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_131444.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_131514.png)

### Longest Repeating Character Replacement | Medium |  

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_131539.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_131600.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_131619.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_131645.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_131707.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_131729.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_131747.png)

### Permutation In String | Medium |  

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_142045.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_142109.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_142132.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_142201.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_142234.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_142301.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_142422.png)

### Valid Parentheses | Easy |

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_142459.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_142520.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_142547.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_142616.png)

### Minimum Stack | Medium |

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_142645.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_142718.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_142743.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_142812.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_142841.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_142905.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_142931.png)

### Evaluate Reverse Polish Notation | Medium |

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143002.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143020.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143052.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143119.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143221.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143242.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143307.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143330.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143404.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143425.png)

### Generate Parentheses | Medium |

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143450.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143519.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143538.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143604.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143626.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143651.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143712.png)

### Daily Temperatures | Medium |

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143743.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143804.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143826.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143901.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143929.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_143955.png)

### Car Fleet | Medium |

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_144025.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_144057.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_144121.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_144147.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_144206.png)

### Binary Search | Easy |

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_144232.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_144303.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_144331.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_144358.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_144423.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_144458.png)

### Search a 2D Matrix | Medium |

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_144531.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_144555.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_144621.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_144654.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_144733.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_144759.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_144825.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_144847.png)

### Koko Eating Bananas | Medium |

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_144914.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_144946.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_145016.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_145045.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_145112.png)

### Find Minimum In Rotated Sorted Array | Medium | 

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_145140.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_145207.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_145234.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_145303.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_145331.png)

### Search In Rotated Sorted Array | Medium |

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_145356.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_145419.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_145505.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_145529.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_145603.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_145630.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_145715.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_145743.png)

### Time Based Key Value Store | Medium |  

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_145813.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_145859.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_145921.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_145943.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_150015.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_150050.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_150117.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_150146.png)

### Reverse Linked List | Easy |

![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_150219.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_150251.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_150318.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_150344.png)
![Local Image](https://github.com/realestateexplorer/CodingInterview/blob/main/assets/Screenshot_150410.png)

### Valid Sudoku | Medium |  
### Longest Consecutive Sequence | Medium |  
### Valid Palindrome | Easy |  
### Two Sum II Input Array Is Sorted | Medium |  
### 3Sum | Medium |  
### Container With Most Water | Medium |  
### Trapping Rain Water | Hard |  
### Best Time to Buy And Sell Stock | Easy |  
### Longest Substring Without Repeating Characters | Medium |  
### Longest Repeating Character Replacement | Medium |  
### Permutation In String | Medium |  
### Minimum Window Substring | Hard |  
### Sliding Window Maximum | Hard |  
### Valid Parentheses | Easy |
### Min Stack | Medium |
### Evaluate Reverse Polish Notation | Medium |  
### Generate Parentheses | Medium |  
### Daily Temperatures | Medium |
### Car Fleet | Medium |
### Largest Rectangle In Histogram | Hard |  
### Binary Search | Easy |
### Search a 2D Matrix | Medium |  
### Koko Eating Bananas | Medium |
### Find Minimum In Rotated Sorted Array | Medium |  
### Search In Rotated Sorted Array | Medium |  
### Time Based Key Value Store | Medium |  
### Median of Two Sorted Arrays | Hard |  
### Reverse Linked List | Easy |
### Merge Two Sorted Lists

### Recents

[Nick Chapsas](https://www.youtube.com/@nickchapsas)

[The Right Way To Return API Errors in .NET](https://www.youtube.com/watch?v=-TGZypSinpw&t=28s)

[Getting Started with Event Sourcing in .NET](https://www.youtube.com/watch?v=n_o-xuuVtmw)

[Getting Started with Dapper in .NET](https://www.youtube.com/watch?v=F1ONxvjdLlc)

[Building Clean Messaging in .NET with NServiceBus](https://www.youtube.com/watch?v=H43eAZAcy58&t=1139s)

[Effective testing in microservice systems - Christian Horsdal - NDC Oslo 2022](https://www.youtube.com/watch?v=8XbuJ_DczL8&t=3063s)

[Mark Gadala-Maria](https://www.youtube.com/@MarkGadala)

[How to Build & Deploy a FULL SaaS App Using AI (Full 2025 Tutorial)](https://www.youtube.com/watch?v=AaHykKBRchg&t=40s)

[xUnit tutorial: How to run unit testing in C#](https://www.youtube.com/watch?v=mOrNhbUjT8Y)

[NO SWAGGER? NO PROBLEM! OpenAPI Made Easy in .NET 9](https://www.youtube.com/watch?v=0qtwYT4n2CM&t=15s)

[Build Microservices At Your Own Pace with .NET Aspire - Jiachen Jiang - CPH DevFest 2024](https://www.youtube.com/watch?v=JzjCi1Sm22Y)

[Why Everyone Will be Using .NET Aspire /w David Fowler](https://www.youtube.com/watch?v=FPwAGfslTJM)

[JavaScript Mastery](https://www.youtube.com/@javascriptmastery)

[Build and Deploy a Fullstack App with Admin Dashboard | Next.js, PostgreSQL, Redis, Auth.js](https://www.youtube.com/watch?v=EZajJGOMWas)

[Ankita Kulkarni]()

[Build and Deploy a Full Stack AI SaaS with Next.js 15, React, Stripe, Tailwind | Full Course (2025)](https://www.youtube.com/watch?v=ewxUC_zweBg&t=362s)

[Code With Antonio](https://www.youtube.com/@codewithantonio)

[Full Stack YouTube Clone with Next.js 15: React, Tailwind, Drizzle, tRPC (2025)](https://www.youtube.com/watch?v=ArmPzvHTcfQ)

[Patrick God](https://www.youtube.com/@PatrickGod)

[JWT Authentication with .NET 9 🚀 Full Course with Roles, JSON Web Tokens & Refresh Tokens](https://www.youtube.com/watch?v=6EEltKS8AwA)

[EF Core 9 🚀 Database First / DB First (Entity Framework Core 9 / .NET 9) & Code-First Migration](https://www.youtube.com/watch?v=NoDk6JVVLkw)

[Nick Chapsas](https://www.youtube.com/@nickchapsas)

[Implementing JWT Authentication in ASP.NET Core](https://www.youtube.com/watch?v=3XoXzEPHdTA&t)


[Sameer Saini](https://www.youtube.com/@SameerSaini)

[ASP.NET Web API CRUD Operations - .NET8 and Entity Framework Core Tutorial](https://www.youtube.com/watch?v=6YIRKBsRWVI)

[Angular 17 CRUD with ASP.NET Core Web API using Entity Framework Core - Full Course](https://www.youtube.com/watch?v=fqR-WbmX8PM&t)

[The Angular Book](https://angular-book.dev/#the-angular-book)

[Code with Ahsan](https://www.youtube.com/@CodeWithAhsan)

[MASTER Angular in 90 Minutes with This Crash Course](https://www.youtube.com/watch?v=oUmVFHlwZsI&t=3773s)

[NgRx Signals Store: Angular State Management Made Simple](https://www.youtube.com/watch?v=g5TvjjeUzMs)

[Angular 19 resource and NgRX Signal Store | Is it really the ULTIMATE State management solution?](https://www.youtube.com/watch?v=8NizpXo4O74&t=31s)

### GitHub

[Phi-3CookBook](https://github.com/microsoft/Phi-3CookBook)

[SemanticKernelCookBook](https://github.com/microsoft/SemanticKernelCookBook)

[ONNX Runtime](https://onnxruntime.ai/)

[Enhance your workflow with extensions](https://github.com/marketplace/models)

Ultimate Guide to 100% Free AI Modules on GitHub [#github](https://www.youtube.com/hashtag/github) [#openai](https://www.youtube.com/hashtag/openai) [#llamas](https://www.youtube.com/hashtag/llamas) [#azure](https://www.youtube.com/hashtag/azure) [#gpt4](https://www.youtube.com/hashtag/gpt4) [#coding](https://www.youtube.com/hashtag/coding)

[Ultimate Guide to 100% Free AI Modules on GitHub](https://www.youtube.com/watch?v=RBWadYAQze8&t=65s)

Learn Microsoft AI

### LINQpad

https://www.cdata.com/kb/tech/rest-ado-linqpad.rst

https://gist.github.com/kbrammer/5512319

### Entity Framework

[dotnet](https://www.youtube.com/@dotnet)

[Entity Framework Core for Beginners](https://www.youtube.com/watch?v=SryQxUeChMc&list=PLdo4fOcmZ0oX7uTkjYwvCJDG2qhcSzwZ6)
 · 
[Playlist](https://www.youtube.com/@dotnet)

[ScholarHat](https://www.youtube.com/@ScholarHat)

[Inner Join, Group Join, & Cross Join with LINQ - C# LINQ Tutorial](https://www.youtube.com/watch?v=l_sGN-ndjpg)

[Entity Framework Core](https://learn.microsoft.com/en-us/ef/core/?WT.mc_id=EducationalEF-c9-niner)

[From Concept to Clarity, Prototyping Your Ideas with LinqPad](https://www.youtube.com/watch?v=rYtXX5wDhUg)

[https://github.com/sgoguen/linqpad](https://github.com/sgoguen/linqpad)

[Episode 11: LINQPad with Joseph Albahari](https://unhandledexceptionpodcast.com/posts/0011-linqpad/)

[LINQPad Tips and Tricks](https://www.danclarke.com/linqpad-tips-and-tricks)

[Full Stack Amigo](https://www.youtube.com/@FullStackAmigo)

[LINQPad Tutorial - SQL and LINQ Made Easy with LinqPad - C#.NET](https://www.youtube.com/watch?v=l1VDKM9tXSs)

### AI model training

[Andrej Karpathy](https://www.youtube.com/@AndrejKarpathy)

[Let's reproduce GPT-2](https://www.youtube.com/watch?v=l8pRSuU81PU)

### .Net Aspire

[WHY and HOW to Add .NET Aspire to ANY .NET API and Web App in Minutes](https://www.youtube.com/watch?v=fN3ufsIF7vs)

### Angular

[Angular Alert Popup - Step-By-Step Guide Without Libraries](https://www.youtube.com/watch?v=De0Mjfhtr0E)

[Angular User Notification: A Step-by-Step Guide | Advanced Angular | Hero to Superhero](https://www.youtube.com/watch?v=HzQ6rM1bphs)

[Custom Toastr | Taking Your Notifications to the Next Level | Advanced Angular | Hero to Superhero](https://www.youtube.com/watch?v=BwlFJH6E8d8)

### API related

[Hasan Aboul Hasan](https://www.youtube.com/@hasanaboulhasan)

[https://learnwithhasan.com/](https://learnwithhasan.com/)

[Sell This Digital Product To Beat The Competition Today!](Sell This Digital Product To Beat The Competition Today!)

[How To Make Money with APIs & AI (Full Guide)](https://www.youtube.com/watch?v=9ywA1hgWKG4)

### Returning Null and C# AI

[Building your first AI Agent with the Semantic Kernel SDK and C#](https://www.youtube.com/watch?v=ZIBSD8ECuiw)

[Nick Chapsas](https://www.youtube.com/@nickchapsas)

[The Right Way to Check for Null in C#](https://www.youtube.com/watch?v=wqDYj0be_og)

[Should you stop returning "null"? | Functional C#](https://www.youtube.com/watch?v=OJjVvPINlYA)

[Zoran Horvat](https://www.youtube.com/@zoran-horvat)

[Avoid Returning Null From Methods – There Is a Better Way To Write Them!](https://www.youtube.com/watch?v=HRLdcMil7Ec)

[Manage Nulls Like a Boss and Never Fail!](https://www.youtube.com/watch?v=mLTD8DECCVQ)

[The Lesson About GUID IDs I Learned the Hard Way](https://www.youtube.com/watch?v=n17U7ntLMt4)

### Databases

[AI RoundTable](https://www.youtube.com/@airoundtable)

[Chat with SQL and Tabular Databases using LLM Agents (DON'T USE RAG!)](https://www.youtube.com/watch?v=ZtltjSjFPDg)

[Host your Database for Free on Github Pages](https://www.youtube.com/watch?v=cYP0k_shdWc)

### Local AI

[Get your own custom Phi-3-mini for your use cases](https://www.youtube.com/watch?v=U5jU4YJodJo)

[NetworkChuck](https://www.youtube.com/@NetworkChuck)

[host ALL your AI locally](https://www.youtube.com/watch?v=Wjrdr0NU4Sk)

[you STILL need a website RIGHT NOW!! (yes, even in 2024)](https://www.youtube.com/watch?v=EXfFBEuCAr0)

[GenAILearniverse](https://www.youtube.com/@GENAILearniverse)

[Learn by Doing: Build 50 Gen AI Projects from Scratch](https://www.youtube.com/watch?v=jaYN-iwgw2g)

### JSON Schema

[JSON Schema Validation in C#](https://www.youtube.com/watch?v=mQxXCd8RCew)

[Working with JSON Schema in Visual Studio](https://www.youtube.com/watch?v=o-UwdUe-YsI)

### Exceptions

[Nick Chapsas](https://www.youtube.com/@nickchapsas)

[Don't throw exceptions in C#. Do this instead](https://www.youtube.com/watch?v=a1ye9eGTB98)

[Exception Handling in ASP.NET Core – Middleware vs Filters – What's Best?](https://www.youtube.com/watch?v=jrkuJulrFok)

[Exceptions slow your app down 3000 times!](https://www.youtube.com/watch?v=gkZh2LuKxK8)

[API Error Messages for a GOOD Developer Experience](https://www.youtube.com/watch?v=NCh-N8JOCXA)

### AutoMapper

[Codewrinkles](https://www.youtube.com/@Codewrinkles)

[AutoMapper and C# – How to Get it Right](https://www.youtube.com/watch?v=6U4rQhKQq1I)
[Don't Use AutoMapper in C#! Do THIS Instead!](https://www.youtube.com/watch?v=-3BGBfvoUJM)

### Conda

[LightingAi](https://lightning.ai/)

[Managing environments](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#activating-an-environment)

conda create -n my_conda_env_with_py311 python=3.11

conda activate myenv


### Transformers

[Vishal Joshi's Tangent](https://vishaljoshi.blogspot.com/)

[Vishal Joshi's Tangent](https://vishaljoshi.blogspot.com/2009/03/web-deployment-webconfig-transformation_23.html)

### Hosting

[Emit.Reviews](https://www.youtube.com/@Emit.Reviews)

[Free Web Hosting Provider That ACTUALLY Works! (2024)](https://www.youtube.com/watch?v=zbbjAGbBlBE)

[Free Web Hosting That ACTUALLY Works](https://www.youtube.com/watch?v=rrHrcRMRTtQ)

### Coding

[https://regexr.com/](https://regexr.com/)

[GPT-Pilot: Best Coding Assistant! Build Prototypes in Minutes! (Installation Tutorial)](https://www.youtube.com/watch?v=BbYW98dc4JE)

[Goodbye GitHub Copilot, Hello Free and Local Alternatives | Open-Source & Private Coding Assistants](https://www.youtube.com/watch?v=HBGicNhDC1g)

### Check Boxes

[Creating a Dynamic Checkbox List in Angular](https://coryrylan.com/blog/creating-a-dynamic-checkbox-list-in-angular)

[Angular Checkbox Example](https://www.concretepage.com/angular/angular-checkbox)

[Angular Checkbox Change Event Example](https://www.itsolutionstuff.com/post/angular-checkbox-change-event-exampleexample.html)

### Car

[Thermostat Replacement and Coolant Flush - Camry V6](https://www.youtube.com/watch?v=SRRpnMcA6vU)

[2003 Toyota Camry - Replacing Spark Plugs and Ignition Coils](https://www.youtube.com/watch?v=-oCW-m-WLHY)

### Learning

[freeCodeCamp.org](https://www.youtube.com/@freecodecamp)

### Azure

[Azure products](https://azure.microsoft.com/en-us/products)

### PDF

[https://github.com/itext/itext7-dotnet](https://github.com/itext/itext7-dotnet)

### C# & Dapper

[IAmTimCorey](https://www.youtube.com/@IAmTimCorey)

[Factory Pattern in C# with Dependency Injection](https://www.youtube.com/watch?v=2PXAfSfvRKY)

[C# Data Access: Complex Objects with Dapper](https://www.youtube.com/watch?v=n7mGEh4_06c)

[Simple C# Data Access with Dapper and SQL - Minimal API Project Part 1](https://www.youtube.com/watch?v=dwMFg6uxQ0I)

[Minimal API in .NET 6 Using Dapper and SQL - Minimal API Project Part 2](https://www.youtube.com/watch?v=5tYSO5mAjXs&t=5s)

[Advanced Dapper in C# - SQL Transactions, Mulitple DataSets, UDTs, and more](https://www.youtube.com/watch?v=eKkh5Xm0OlU)

### AI

Fine Tuning

[Shaw Talebi](https://www.youtube.com/@ShawhinTalebi)

[How to Improve LLMs with RAG (Overview + Python Code)](https://www.youtube.com/watch?v=Ylz779Op9Pw)

[QLoRA—How to Fine-tune an LLM on a Single GPU (w/ Python Code)](https://www.youtube.com/watch?v=XpoKB3usmKc)

Deploying AI

[Run Code Llama 70B in the cloud](https://www.youtube.com/watch?v=qvkXPt8lcEE)

[https://github.com/christianrice/demos/tree/454e3a869b55aa04942542b0f3e7447c9d7f43b2/2024_01_30%20-%20Code%20Llama%2070B](https://github.com/christianrice/demos/tree/454e3a869b55aa04942542b0f3e7447c9d7f43b2/2024_01_30%20-%20Code%20Llama%2070B)

[https://www.together.ai/](https://www.together.ai/)

[https://www.anyscale.com/](https://www.anyscale.com/)

IndyDevDan

[AI Coding Assistants EXPOSED: Tackling 5 BIG Problems (and Solutions) of AI Copilots](https://www.youtube.com/watch?v=-D-M1etGzPw)

Aider + Cursor

[Maya Akim](https://www.youtube.com/@maya-akim)

[How I Made AI Assistants Do My Work For Me: CrewAI](https://www.youtube.com/watch?v=kJvXT25LkwA)

[WorldofAI](https://www.youtube.com/@intheworldofai)

[X-Force: Create AI Agents with a Drag-and-Drop UI on the WEB for FREE!](https://www.youtube.com/watch?v=N26Uu2KpPGU)

[TaskingAI: Easily Build LLM Apps and Agents With Your Data! (Opensource)](https://www.youtube.com/watch?v=FuQ4yvFnpPA)

[BentoML: Build, Ship, and Scale Any LLM, RAG, GenAI, Application OR Framework!](https://www.youtube.com/watch?v=TPun8EVYdj8)

[Codeqai: AI Coding Assistant That Semantically Chats with Your Codebase!](https://www.youtube.com/watch?v=RA_jYH05avk)

[Matthew Berman](https://www.youtube.com/@matthew_berman)

[AI Agent Tutorial - Automate REAL WORLD Tasks From Scratch](https://www.youtube.com/watch?v=8R7QOJgGyIQ)

[FINALLY! Open-Source "LLaMA Code" Coding Assistant (Tutorial)](https://www.youtube.com/watch?v=gY_E3QBZ-NE)

[https://shop.massedcompute.com/](https://shop.massedcompute.com/)

[GPT-4 Vision + Zapier + MindStudio (INSANE Automations)](https://www.youtube.com/watch?v=paWWWwdZ_es)

[AutoGen Studio 2.0 Tutorial - Skills, Multi-Agent Teams, and REAL WORLD Use Cases (NO CODE)](https://www.youtube.com/watch?v=4ZqJSfV4818)

[AutoGen Studio Tutorial - NO CODE AI Agent Builder (100% Local)](https://www.youtube.com/watch?v=mUEFwUU0IfE)

[AutoGen Tutorial 2.0 🔥 How to Build POWERFUL AI Agents with AutoGen Studio UI](https://www.youtube.com/watch?v=Cl19yWHhc2g)

[Thinking Abacus](https://www.thinkingabacus.com/)

[Run ANY Open-Source Model LOCALLY (LM Studio Tutorial)](https://www.youtube.com/watch?v=yBI1nPep72Q)

[How To Install ChatDev 👑 An Entire AI Tech Team Building Your Apps (re-upload)](https://www.youtube.com/watch?v=yoAWsIfEzCw)

[LLM Fine Tuning Crash Course: 1 Hour End-to-End Guide](https://www.youtube.com/watch?v=mrKuDK9dGlg)

[LLM Fine Tuning Crash Course: 1 Hour End-to-End Guide](https://www.youtube.com/watch?v=mrKuDK9dGlg&list=RDCMUC-zVytOQB62OwMhKRi0TDvg&start_radio=1&rv=mrKuDK9dGlg&t=4)

[How to Fine-Tune an LLM with a PDF - Langchain Tutorial](https://www.youtube.com/watch?v=bOS929yCkGE&list=PLp9pLaqAQbY3LbMiQqQ0iwv1W6J10WzZS&index=3)

[notebook for the above](https://colab.research.google.com/drive/1RXTs4FPcFCVb9_ZAWBBxLoYQEcKz37x9)

[Power Each AI Agent With A Different LOCAL LLM (AutoGen + Ollama Tutorial)](https://www.youtube.com/watch?v=y7wMTwJN7rA)

[Using Ollama To Build a FULLY LOCAL "ChatGPT Clone"](https://www.youtube.com/watch?v=rIRkxZSn-A8)

[MemGPT + Open-Source Models Tutorial 🔥 Insane Power](https://www.youtube.com/watch?v=QCdQe8CdWV0)

[API For Open-Source Models 🔥 Easily Build With ANY Open-Source LLM](https://www.youtube.com/watch?v=8nZZ2oQhx4E)

[Ollama Is INSANE: Building Open-Source ChatGPT From Scratch (FULLY Local Tutorial)](https://www.youtube.com/watch?v=rIRkxZSn-A8)

[https://gist.github.com/mberman84/a1291cfb08d0a37c3d439028f3bc5f26](https://gist.github.com/mberman84/a1291cfb08d0a37c3d439028f3bc5f26)

[GPT Pilot ✈️ Build Full Stack Apps with a SINGLE PROMPT (Made for Devs)](https://www.youtube.com/watch?v=iwLe6UWyaS4)

[PrivateGPT 2.0 - FULLY LOCAL Chat With Docs (PDF, TXT, HTML, PPTX, DOCX, and more)](https://www.youtube.com/watch?v=XFiof0V3nhA)

[PrivateGPT Installation](https://gist.github.com/mberman84/9b3c281ae5e3e92b7e946f6a09787cde)

[A private ChatGPT with all the knowledge from your company](https://www.privategpt.io/#projects)

[Azure AI Studio](https://ai.azure.com/)

[Azure AI | Document Intelligence Studio](https://documentintelligence.ai.azure.com/)

[Azure AI Studio Examples](https://github.com/Azure-Samples/azureai-samples)

[https://conda.io/projects/conda/en/latest/user-guide/getting-started.html](https://conda.io/projects/conda/en/latest/user-guide/getting-started.html)

[Azure AI Studio deep dive demo](https://www.youtube.com/watch?v=Qes7p5w8Tz8&t=5s)

[Build your own copilots with Azure AI Studio](https://www.youtube.com/watch?v=3hZorLy6JiA)

[Dave Ebbelaar](https://www.youtube.com/@daveebbelaar)

[How to Build an AI Document Chatbot in 10 Minutes](https://www.youtube.com/watch?v=riXpu1tHzl0)

[https://www.projectpro.io/](https://www.projectpro.io/)

[https://www.kaggle.com/](https://www.kaggle.com/)

[Hugging Face + Langchain in 5 mins | Access 200k+ FREE AI models for your AI apps](https://www.youtube.com/watch?v=_j7JEDWuqLE)

[https://huggingface.co/](https://huggingface.co/)

[https://www.langchain.com/](https://www.langchain.com/)

[https://www.pinecone.io/](https://www.pinecone.io/)

### Azure Search

[How to use Azure.Search.Documents in a C# .NET Application](https://learn.microsoft.com/en-us/azure/search/search-howto-dotnet-sdk)

[Quickstart: Create a search index in PowerShell using REST APIs](https://learn.microsoft.com/en-us/azure/search/search-get-started-powershell)

[C# samples for Azure AI Search](https://learn.microsoft.com/en-us/azure/search/samples-dotnet)

[Azure AI Document Intelligence Code Samples](https://github.com/microsoft/Form-Recognizer-Toolkit/tree/main/SampleCode)

[Manage your Azure AI Search service with REST APIs](https://learn.microsoft.com/en-us/azure/search/search-manage-rest#create-or-update-a-service)

[Create an Azure AI Search service in the portal](https://learn.microsoft.com/en-us/azure/search/search-create-service-portal)

[Microsoft Developer](https://www.youtube.com/@MicrosoftDeveloper)

[Elevate your document management with Azure AI Document Intelligence](https://www.youtube.com/watch?v=ucEnSLUpuNM)

[Announcing general availability of vector search and semantic ranker in Azure AI Search](https://techcommunity.microsoft.com/t5/ai-azure-ai-services-blog/announcing-general-availability-of-vector-search-and-semantic/ba-p/3978525)

[C# (CSharp) Microsoft.Azure.Search SearchIndexClient Examples](https://csharp.hotexamples.com/examples/Microsoft.Azure.Search/SearchIndexClient/-/php-searchindexclient-class-examples.html)

[Azure AI Search documentation](https://learn.microsoft.com/en-us/azure/search/)

[Praveen Borra - Cloud Learning Path](https://www.youtube.com/@PraveenBorra)

[Azure Cognitive Search | Create an Azure Cognitive Search index in Azure portal | Azure AI Tutorial](https://www.youtube.com/watch?v=r1X9I0Bs6ls)

[Microsoft Azure](https://www.youtube.com/@MicrosoftAzure)

[Introducing Vector Search in Azure Cognitive Search | Azure Friday](https://www.youtube.com/watch?v=Bd9LWW4cxEU)

[Azure for .NET developers](https://learn.microsoft.com/en-us/dotnet/azure/)

[Azure SDK Releases](https://azure.github.io/azure-sdk/releases/latest/dotnet.html)

[Azure SDK for .NET](https://azure.github.io/azure-sdk-for-net/index.html)

## Powershell

[JackedProgrammer](https://www.youtube.com/@jackedprogrammer)

[PowerShell Tutorials : PSWriteHTML - Part 5 - Charts](https://www.youtube.com/watch?v=P7g6rsESauQ)

[Manage your Azure AI Search service with PowerShell](https://learn.microsoft.com/en-us/azure/search/search-manage-powershell)

### Azure Service Bus

Rahul Nath

[AZURE SERVICE BUS QUEUE - Getting Started | Azure Series](https://www.youtube.com/watch?v=sjgG3Q2GbeA)

[https://rahulpnath.visualstudio.com/YouTube%20Samples/_git/service-bus-queues](https://rahulpnath.visualstudio.com/YouTube%20Samples/_git/service-bus-queues)

[AZURE SERVICE BUS TOPICS & SUBSCRIPTIONS- Getting Started | Azure Series](https://www.youtube.com/watch?v=YFKrguSrOAM)

[https://rahulpnath.visualstudio.com/DefaultCollection/YouTube%20Samples/_git/service-bus-topics](https://rahulpnath.visualstudio.com/DefaultCollection/YouTube%20Samples/_git/service-bus-topics)

### Service Fabric

jumpstartCS

[Azure Service Fabric Tutorial](https://www.youtube.com/playlist?list=PLalrWAGybpB_dBdtvLXUjOFp78X97lren)

### Console

[Nick Chapsas](https://www.youtube.com/@nickchapsas)

[This is Best Way To Create CLI Apps in .NET](https://www.youtube.com/watch?v=4KHFrbJHCHc)

[https://github.com/mayuki/Cocona](https://github.com/mayuki/Cocona)

[Cronin Technology](https://www.youtube.com/@cronintechnology9901)

[Creating a C# console application with dependency injection](https://www.youtube.com/watch?v=y4BNWvdgccs)

Afresh Developer

[.NET Core Console Application](https://www.youtube.com/playlist?list=PLeTzx0f5ImZ8uCyckGrR_epFXsFJagh0u)

[BoostMyTool](https://www.youtube.com/@BoostMyTool)

[How to read appsettings.json in ASP.NET Core (.NET 7) | Read appsettings.json Parameters](https://www.youtube.com/watch?v=KdUX6K0FzbM)

[IAmTimCorey](https://www.youtube.com/@IAmTimCorey)

[.NET Core Console App with Dependency Injection, Logging, and Settings](https://www.youtube.com/watch?v=GAOCe-2nXqc)

### HttpClient

[gavilanch3](https://www.youtube.com/@gavilanch3803)

[HttpClient in C#](https://www.youtube.com/playlist?list=PLiG4KxH00ZpnmuSsIrQ3IGTUUfl_Gl1AH)

[https://github.com/gavilanch/HttpClientTutorialEng](https://github.com/gavilanch/HttpClientTutorialEng)

### .NET Aspire overview

[.NET Aspire documentation (Preview)](https://learn.microsoft.com/en-us/dotnet/aspire/)

[.NET Aspire overview](https://learn.microsoft.com/en-us/dotnet/aspire/get-started/aspire-overview)

[https://github.com/dotnet/aspire-samples](https://github.com/dotnet/aspire-samples)

[Nick Chapsas](https://www.youtube.com/@nickchapsas)

[https://www.youtube.com/watch?v=DORZA_S7f9w](https://www.youtube.com/watch?v=DORZA_S7f9w)

### HangFire

[Hangfire](https://www.hangfire.io/)

Coding Droplets

[Hangfire - Hangfire in .Net Core | Hangfire Asp.Net Core](https://www.youtube.com/watch?v=lsP5ZjcFtMM)

### Azure Service Fabric

[Azure Service Fabric documentation](https://learn.microsoft.com/en-us/azure/service-fabric/)

[jumpstartCS](https://www.youtube.com/@jumpstartCS)

[Azure Service Fabric Tutorial](https://www.youtube.com/playlist?list=PLalrWAGybpB_dBdtvLXUjOFp78X97lren)

### CodeSpaces

[https://psychic-guide-5xxpj5rpx97c4vp4.github.dev/](https://psychic-guide-5xxpj5rpx97c4vp4.github.dev/)

### LINQ

[dotnet](https://www.youtube.com/@dotnet)

[C# and LINQ For Data Access with EF Core | .NET Conf: Focus on MAUI](https://www.youtube.com/watch?v=i6UpskpyEiA)

[Entity Framework documentation hub](https://aka.ms/efdocs)

[freeCodeCamp.org](https://www.youtube.com/@freecodecamp)

[Advanced C# – LINQ Tutorial](https://www.youtube.com/watch?v=5l2qA3Pc83M)

[https://github.com/GavinLonDigital/ThePretendCompanyApplication](https://github.com/GavinLonDigital/ThePretendCompanyApplication)

[https://github.com/GavinLonDigital/LINQExamples_1](https://github.com/GavinLonDigital/LINQExamples_1)

[https://github.com/GavinLonDigital/LINQExamples_2](https://github.com/GavinLonDigital/LINQExamples_2)

[https://github.com/GavinLonDigital/LINQExamples_3](https://github.com/GavinLonDigital/LINQExamples_3)

### OpenAi

[The DotNet Office](https://www.youtube.com/@TheDotNetOffice)

[Integrate OpenAI with .NET Core and Angular15 | ChatGPT Completions In .NET Core Web API & Angular15](https://www.youtube.com/watch?v=Ckty94DDhzc)

[https://github.com/TheDotNetOffice/OpenAI-with-DotnetCore-and-Angular15](https://github.com/TheDotNetOffice/OpenAI-with-DotnetCore-and-Angular15)

### REST API testing

Adam Driscoll

[Call REST APIs with Invoke-RestMethod in PowerShell](https://www.youtube.com/watch?v=wpquzkKGxVM)

[https://github.com/adamdriscoll/youtube/tree/main/PowerShell/Calling%20REST%20APIs%20with%20Invoke-RestMethod%20in%20PowerShell](https://github.com/adamdriscoll/youtube/tree/main/PowerShell/Calling%20REST%20APIs%20with%20Invoke-RestMethod%20in%20PowerShell)

### Entity Framework Core

[Entity Framework documentation hub](https://learn.microsoft.com/en-us/ef/)

[Entity Framework Core for Beginners](https://www.youtube.com/watch?v=SryQxUeChMc&list=PLdo4fOcmZ0oX7uTkjYwvCJDG2qhcSzwZ6)

Microsoft

[ASP.NET Web API Video 2012](https://learn.microsoft.com/en-us/aspnet/web-api/videos/getting-started/aspnet-web-api)

[ASP.NET Core MVC with EF Core - tutorial series](https://learn.microsoft.com/en-us/aspnet/core/data/ef-mvc/?view=aspnetcore-8.0)

[https://github.com/dotnet/AspNetCore.Docs/tree/main/aspnetcore/data/ef-mvc/intro/samples/cu-final](https://github.com/dotnet/AspNetCore.Docs/tree/main/aspnetcore/data/ef-mvc/intro/samples/cu-final)

[Iamluckydeveloper](https://www.youtube.com/@Iamluckydeveloper)

[Create Database Structure Using Visual Studio DB Project | .NET 7 WEB API - Tutorial 3](https://www.youtube.com/watch?v=Pm6TS9R4opo&list=PL5M4ov_Ptqakp99MB6Jlraii8f_wmfR-u&index=4)
7:09
CREATE TABLE [dbo].[Companies]
(
[Id] VARCHAR(22) NOT NULL,
[PagingOrder] INT NOT NULL IDENTITY(1,1),
[Name] VARCHAR(50) NOT NULL,
[Address] VARCHAR(60) NOT NULL,
[Country] VARCHAR(50) NOT NULL,
CONSTRAINT [PK_Companies] PRIMARY KEY CLUSTERED ([ID} ASC),
CONSTRAINT [UK_Companies_PagingOrder] UNIQUE NONCLUSTERED (PagingOrder),
INDEX [IX_Companies_Name] NONCLUSTERED (Name)
)

CREATE TABLE [dbo].[Employees]
(
[Id] VARCHAR(22) NOT NULL,
[PagingOrder] INT NOT NULL IDENTITY(1,1),
[Name] VARCHAR(50) NOT NULL,
[Age] INT NOT NULL,
[Position] VARCHAR(60) NOT NULL,
[CompanyId] VARCHAR(50) NOT NULL,
[IsArchived] BIT NOT NULL DEFAULT 0,
[CreatedOn] DATETIME NOT NULL DEFAULT GETDATE(),
[ModifiedOn] DATETIME NOT NULL DEFAULT GETDATE(),
[Salary] DECIMAL(10,2) NOT NULL,
CONSTRAINT [PK_Employees] PRIMARY KEY CLUSTERED ([ID} ASC),
CONSTRAINT [UK_Employees_Companies] FOREIGN KEY ([CompanyId]) REFERENCES [dbo].[tblCompanies] ([Id]),
CONSTRAINT [UK_Employees_Employees] UNIQUE NONCLUSTERED (PagingOrder),
INDEX [IX_Employees_CreatedOn] NONCLUSTERED (CreatedOn),
INDEX [IX_Employees_Name] NONCLUSTERED (Name)
)

Ravindra Devrani

[Apply searching, sorting and pagination in asp.net core mvc (server side)](https://www.youtube.com/watch?v=-G6U34wifN4)
[https://drive.google.com/file/d/1jS7_fl7wc0yoinS1vNDGH8ctu3bKVwax/view](https://drive.google.com/file/d/1jS7_fl7wc0yoinS1vNDGH8ctu3bKVwax/view)

Kaushik Roy Chowdhury

[How to Do Pagination of Web API in ASP NET 6.0 with EFCore ?](https://www.youtube.com/watch?v=jitUg6uumxw)

[https://github.com/krchome/ASPNET6WebApiDemo](https://github.com/krchome/ASPNET6WebApiDemo)

tutorialsEU - C#

[ASP.net Pagination - Adding a pagination system to a Web API](https://www.youtube.com/watch?v=fhomCI3bsIM)

[Milan Jovanović](https://www.youtube.com/@MilanJovanovicTech)
[Adding Filtering, Sorting And Pagination To a REST API | .NET 7](https://www.youtube.com/watch?v=X8zRvXbirMU)

[CodAffection](https://www.youtube.com/@CodAffection)

[Asp.Net Core Web API CRUD with Angular 16](https://www.youtube.com/watch?v=OZGdKYzUYvU&list=PLjC4UKOOcfDQtElvsn1ZCAHatLtqDrTgQ)

[httpsgithub.comCodAffectionAsp.Net-Core-Web-API-CRUD-Operations-with-Angular-16.git](httpsgithub.comCodAffectionAsp.Net-Core-Web-API-CRUD-Operations-with-Angular-16.git)

[Study Mash](https://www.youtube.com/@StudyMash)

[Build Real App in Angular 11 and .Net Core Web API](https://www.youtube.com/watch?v=xKsdnnOXvAs&list=PL_NVFNExoAxclqXo9fLAeP0G2Qp56Fu8C)

[https://github.com/webtrainer-in/HSPA](https://github.com/webtrainer-in/HSPA)

### .NET 8

[Shawn Wildermuth]()

[Coding Short: Using Bearer Tokens in .NET 8 Identity](https://www.youtube.com/watch?v=owoy6DG0UG0)

[https://github.com/shawnwildermuth/codingshorts/tree/main/mapidentityapi](https://github.com/shawnwildermuth/codingshorts/tree/main/mapidentityapi)

[Patrick God]()

[.NET 8 Authentication with Identity in a Web API with Bearer Tokens & Cookies](https://www.youtube.com/watch?v=8J3nuUegtL4)

[Frank Liu](https://www.youtube.com/@FrankLiuSoftware)

[Web API Development in .NET 8 in 2 Hours | ASP.NET CORE | RESTFUL API](https://www.youtube.com/watch?v=SsnpkRNhpmk)

### Editor
[Your instant dev environment](https://github.com/codespaces)

### Dapper

[Nihira Techiees](https://www.youtube.com/@NihiraTechiees)

[.NET 7.0 Web API CRUD actions using dapper and SqlServer](https://www.youtube.com/watch?v=wErQH7foJIY)

[https://github.com/nihira2020/LearnDapper](https://github.com/nihira2020/LearnDapper)

[.NET 7.0 Tutorial](https://www.youtube.com/playlist?list=PLfyWdpsiUiPCwx4-ovE56exNzwVwAIPgU)

[.NET 7.0 Web API Full course with CRUD actions, Authentication, FileHandling & IIS Deployment - 2023](https://www.youtube.com/watch?v=zNRVz7dgfuE)

[https://github.com/nihira2020/WEBAPI_CORE_7](https://github.com/nihira2020/WEBAPI_CORE_7)

[https://github.com/nihira2020/Database/blob/main/Test_DB_Script.sql](https://github.com/nihira2020/Database/blob/main/Test_DB_Script.sql)

### AutoMapper

https://automapper.org/

### LINQ
[freeCodeCamp.org](https://www.youtube.com/@freecodecamp)

[Advanced C# – LINQ Tutorial](https://www.youtube.com/watch?v=5l2qA3Pc83M)

https://github.com/GavinLonDigital/ThePretendCompanyApplication
https://github.com/GavinLonDigital/LINQExamples_1
https://github.com/GavinLonDigital/LINQExamples_2
https://github.com/GavinLonDigital/LINQExamples_3

[Nick Chapsas](https://www.youtube.com/@nickchapsas)

[Creating Dashboards with .NET 8’s New Metrics!](https://www.youtube.com/watch?v=A2pKhNQoQUU)

[https://github.com/Elfocrash](https://github.com/Elfocrash)

# ADO.NET

Microsoft

[Homepage for client programming to Microsoft SQL Server](https://learn.microsoft.com/en-us/sql/connect/homepage-sql-connection-programming?view=sql-server-ver16)

[ADO.NET – Create Records in ASP.NET Core](https://www.yogihosting.com/create-records-ado-net-aspnet-core/)

[CRUD Operations Using ASP.NET Core And ADO.NET](https://www.c-sharpcorner.com/article/crud-operations-using-asp-net-core-and-ado-net/)

[Biswa Ranjan](https://www.youtube.com/@BiswaRanjan)

[How to Implement ADO .NET with ASP .NET Core 7.0](https://www.youtube.com/watch?v=JzXPZjKDFG0)

[https://shorturl.at/AEIJV](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbmxZRGs4ejcwYTBWU01nZXl1a2ljQTFFdFZxd3xBQ3Jtc0ttZnVNeWk1Um1OcmJ2d1dWODM0dlBlNkxLUzlSajRPM2U5c1ljVVR4TXA5T2hjYmsxb0RzZEwtazdsQTA0UFFrZjFLUFAzLXFjZ1cwZXA0dlRNTWJuNHl2QjhqdWZJVmV5Umc2TEJ3UW1DcEF0c09Xbw&q=https%3A%2F%2Fshorturl.at%2FAEIJV&v=JzXPZjKDFG0)

[https://github.com/shamimuddin1419/CRUD-operations-using-ASP.NET-Core-and-ADO.NET](https://github.com/shamimuddin1419/CRUD-operations-using-ASP.NET-Core-and-ADO.NET)

[worker services in .NET 7.0 | create windows services in .NET 7.0 (Serilog + Dependency injection)](https://www.youtube.com/watch?v=NCQD6UkwrtA&list=PLfyWdpsiUiPCwx4-ovE56exNzwVwAIPgU&index=7)
[https://github.com/nihira2020/Userupdateservice](https://github.com/nihira2020/Userupdateservice)

[Noor Codelogics](https://www.youtube.com/@noorcodelogics8588)

[How to Use ADO .NET in ASP MVC .NET 6 Core application?](https://www.youtube.com/watch?v=QN4gKyCEzHA)

[Blazor .NET 7 CRUD using ADO.NET & Stored Procedures | Blazor CRUD Operations | C# Blazor CRUD](https://www.youtube.com/watch?v=TCLLVz8Wk3A)

[https://github.com/NoorNashad/BlazorCRUDAppNet7](https://github.com/NoorNashad/BlazorCRUDAppNet7)

[Digital TechJoint](https://www.youtube.com/@DigitalTECHJOINT)

[How to use ADO.NET in ASP.NET Core web application](https://www.youtube.com/watch?v=ox3x3JQHCgo)

[How To Implement CRUD Operations in ASP.NET Using ADO.NET - Complete Guide](https://www.youtube.com/watch?v=6MLLzFZ6P2w)

ScholarHat

[ADO.NET with ASP.NET Core | ADO.NET Tutorial For Beginners](https://www.youtube.com/watch?v=etXFpPwMSqw)

[CodeWithGopi](https://www.youtube.com/@CodeWithGopi)

[CRUD Operations Using ASP.NET Core And ADO.NET | With SQL Stored Procedures | .Net 7.0](https://www.youtube.com/watch?v=M1d-DdD067s)

[https://github.com/gpaptechnologies](https://github.com/gpaptechnologies)

https://codewithgopi.blogspot.com/

[Full CRUD Operations Using ASP.NET Core And ADO.NET | CRUD with SQL Stored Procedure | .Net 7.0](https://www.youtube.com/watch?v=7OjZf6IyFxU)


### Git

[10 Git Commands Every Developer Should Know](https://www.freecodecamp.org/news/10-important-git-commands-that-every-developer-should-know/)

[Introduction to Git | Git Architecture | Azure DevOps Tutorial | An IT Professional](https://www.youtube.com/watch?v=zKPrS1n9FBk)

[SavvyNik](https://www.youtube.com/@SavvyNik)
[The Git Flow - A Guide to Using Git Effectively for Beginners - Crash Course on Linux](https://www.youtube.com/watch?v=zTgXYR4PZ04)

[Dave Gray](https://www.youtube.com/@DaveGrayTeachesCode)
[Git Tutorial for Absolute Beginners](https://www.youtube.com/watch?v=CvUiKWv2-C0)
[https://courses.davegray.codes/git-cheatsheet-for-beginners](https://courses.davegray.codes/git-cheatsheet-for-beginners)

### Git Cheat Sheet
[git cheat sheet](https://education.github.com/git-cheat-sheet-education.pdf)

[Git Cheat Sheet – 50 Git Commands You Should Know](https://www.freecodecamp.org/news/git-cheat-sheet/)

### [Questpond](https://www.youtube.com/@questpondvideos)
[Azure DevOps Step by Step Tutorial for Beginners | DevOps Tutorial](https://www.youtube.com/watch?v=aonA7Kb7WGE)

### [OmegaCodex](https://www.youtube.com/@omegacodex)
[Azure DevOps - How To Deploy Webapp to IIS Server | Deployment Groups](https://www.youtube.com/watch?v=zpvSfbUvl-U)

[Implement API Gateways with Ocelot](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/multi-container-microservice-net-applications/implement-api-gateways-with-ocelot)


### Coding Droplets

[Microservice Architecture](https://www.youtube.com/playlist?list=PLzewa6pjbr3JQKhB_U_FiuYwQC70i-TyU)

[Microservice Architecture](https://www.youtube.com/watch?v=gPInkLCfalE&list=PLzewa6pjbr3JQKhB_U_FiuYwQC70i-TyU)

[Ocelot API Gateway JWT Authentication Tutorial](https://www.youtube.com/watch?v=P2osfctiHAc)

### ADO.Net Core

[How To: Create API CRUD Operations in .NET 6 using ADO.NET](https://fikemifemi-fred.hashnode.dev/how-to-create-api-crud-operations-in-net-6-using-adonet)

https://www.yogihosting.com/ado-net-aspnet-core/

### Kafka

[Apache Kafka - 2022 Edition {.NET 6 Consumer and Producer, Docker containerized Kafka services}](https://www.youtube.com/watch?v=A4Y7z6wFRk0)
[https://github.com/choudhurynirjhar](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbDdwZVotYm5semFmVFJGLS0yTUFHWC1IbkhyZ3xBQ3Jtc0trR25vM0NZV0p0Rzl3Nzktd2tQZU9wcnNXQ2tXaHB5QjN5b0I0cFRtYURycXRrTnV5VmRValhiRm05NlNiY0VNdW5mbWt6akQ2NFhtY2p6X19SeXRBYVY1T1ozREIwSTNFdm1vS0RYbkpRa3AyTUxlOA&q=https%3A%2F%2Fgithub.com%2Fchoudhurynirjhar&v=A4Y7z6wFRk0)

### [DotNetMastery](https://www.youtube.com/@DotNetMastery)

[Learn ASP.NET Core MVC (.NET 6) - Full Course](https://www.youtube.com/watch?v=hZ1DASYd9rk)

[https://github.com/bhrugen/Bulky/tree/3d83a49c70ebf3ed043e9415a0dcd782f62f5bf7](https://github.com/bhrugen/Bulky/tree/3d83a49c70ebf3ed043e9415a0dcd782f62f5bf7)

[Introduction to .NET Microservices (.NET 8)](https://www.youtube.com/watch?v=Nw4AZs1kLAs)

[https://github.com/bhrugen/Mango_Microservices](https://github.com/bhrugen/Mango_Microservices)

[RESTful API with .NET Core (.NET 7) - Full Course for Beginners](https://www.youtube.com/watch?v=_uZYOgzYheU)
[https://github.com/bhrugen](https://github.com/bhrugen)

### Interview Questions And Answers

[Top C# Interview Questions And Answers | C# Interview Preparation | C# Training | Simplilearn](https://www.youtube.com/watch?v=1u5E_GiXF9M)

### Git
[7 Git Tips To Overcome Your Fear of Version Control](https://www.youtube.com/watch?v=TPyfM8ns_MY)

https://dotnetfiddle.net/

Annotations in .Net Core: https://levelup.gitconnected.com/20-important-data-annotations-in-asp-net-core-mvc-f0935dd91661
Entity Framework: https://learn.microsoft.com/en-us/ef/efcore-and-ef6/
https://learn.microsoft.com/en-us/aspnet/core/security/authorization/simple?view=aspnetcore-7.0

## 1. Arrays & Hashing

### [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/)
Given an integer array nums, return true if any value appears at least twice in the array, and return false if every element is distinct.
***
HashSet<int> set = new HashSet<int>();
set.Contains(x)
***
public class Solution {
    public bool ContainsDuplicate(int[] nums) {
        HashSet<int> set = new HashSet<int>();
        
        foreach (int x in nums){
            if (set.Contains(x)) return true;
            set.Add(x);
        }
        return false;
    }
}

### [Valid Anagram](https://leetcode.com/problems/valid-anagram/)
Given two strings s and t, return true if t is an anagram of s, and false otherwise.

An Anagram is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once.
***
Dictionary<char, int> sCounts = new Dictionary<char, int>();
sCounts[s[i]] = 1 + (sCounts.ContainsKey(s[i]) ? sCounts[s[i]] : 0);
***
public class Solution {
    public bool IsAnagram(string s, string t) {
        if (s.Length != t.Length) return false;
        if (s == t) return true;

        Dictionary<char, int> sCounts = new Dictionary<char, int>();
        Dictionary<char, int> tCounts = new Dictionary<char, int>();
        
        for (int i = 0; i < s.Length; i++) {
            sCounts[s[i]] = 1 + (sCounts.ContainsKey(s[i]) ? sCounts[s[i]] : 0);
            tCounts[t[i]] = 1 + (tCounts.ContainsKey(t[i]) ? tCounts[t[i]] : 0);
        }

        foreach (char c in sCounts.Keys) {
            int tCount = tCounts.ContainsKey(c) ? tCounts[c] : 0;
            if (sCounts[c] != tCount) return false;
        }
        return true;
    }
}

### [Two Sum](https://leetcode.com/problems/two-sum/)
Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target.

You may assume that each input would have exactly one solution, and you may not use the same element twice.

You can return the answer in any order.
***
Dictionary<int, int> indices = new Dictionary<int, int>();
indices.ContainsKey(diff)
***
public class Solution {
    public int[] TwoSum(int[] nums, int target) {
        Dictionary<int, int> indices = new Dictionary<int, int>();

        for (int i = 0; i < nums.Length; i++) {
            var diff = target - nums[i];
            if (indices.ContainsKey(diff)) {
                return new int[] {indices[diff], i};
            }
            indices[nums[i]] = i;
        }
        return null;
    }
}

### [Group Anagrams](https://leetcode.com/problems/group-anagrams/)
Given an array of strings strs, group the anagrams together. You can return the answer in any order.

An Anagram is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once.
***
var groups = new Dictionary<string, IList<string>>();
char[] hash = new char[26];
***
public class Solution {
    public IList<IList<string>> GroupAnagrams(string[] strs) {
        var groups = new Dictionary<string, IList<string>>();

        foreach (string s in strs) {
            char[] hash = new char[26];
            foreach (char c in s) {
                hash[c - 'a']++;
            }
            
            string key = new string(hash);
            if (!groups.ContainsKey(key)) {
                groups[key] = new List<string>();
            }
            groups[key].Add(s);
        }
        return groups.Values.ToList();
    }
}

### [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)
Given an integer array nums and an integer k, return the k most frequent elements. You may return the answer in any order.
***
int[] arr = new int[k];
var dict = new Dictionary<int, int>();
***
public class Solution {
    public int[] TopKFrequent(int[] nums, int k) {
        int[] arr = new int[k];
        var dict = new Dictionary<int, int>();
        for (int i = 0; i < nums.Length; i++)
        {
            if (dict.ContainsKey(nums[i]))
            {
                dict[nums[i]]++;
            }
            else
            {
                dict.Add(nums[i], 1);    
            }
        }
        
        var pq = new PriorityQueue<int, int>();
        foreach (var key in dict.Keys)
        {
            pq.Enqueue(key, dict[key]);
            if (pq.Count > k) pq.Dequeue();
        }
        int i2 = k;
        while (pq.Count > 0) {
            arr[--i2] = pq.Dequeue();
        }
        return arr;
    }
}

### [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/)
Given an integer array nums, return an array answer such that answer[i] is equal to the product of all the elements of nums except nums[i].

The product of any prefix or suffix of nums is guaranteed to fit in a 32-bit integer.

You must write an algorithm that runs in O(n) time and without using the division operation.
***
int[] res = new int[nums.Length];    
***
public class Solution {
    public int[] ProductExceptSelf(int[] nums) {
        int prefix = 1, postfix = 1;
        int[] res = new int[nums.Length];        
        
        for(int i = 0; i < nums.Length; i++){
            res[i] = prefix;
            prefix *= nums[i];             
        }
        
        for(int i = nums.Length-1; i>=0; i--){
            res[i] *= postfix;
            postfix *= nums[i];          
        }
        return res;
    }
}

### [Encode and Decode Strings](https://www.lintcode.com/problem/659/)
Design an algorithm to encode a list of strings to a string. The encoded string is then sent over the network and is decoded back to the original list of strings.

Please implement encode and decode
***
return string.Concat(strs.SelectMany(s=>  $"{s.Length}#{s}"));
var res = new List<string>();
int.TryParse(s.Substring(i, j-i), out var len);
***
public class Codec {

   public string encode(IList<string> strs) {
      return string.Concat(strs.SelectMany(s=>  $"{s.Length}#{s}"));
   }

   public IList<string> decode(string s) {
      var res = new List<string>();
    
      var i = 0;
      while (i < s.Length) {
         var j = i;
         while (s[j] != '#') {
            ++j;
         }

         int.TryParse(s.Substring(i, j-i), out var len);
         j++;
         res.Add(s.Substring(j, len));
         i = j + len;
      }

      return res;
   }
}

### [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/)
Given an unsorted array of integers nums, return the length of the longest consecutive elements sequence.

You must write an algorithm that runs in O(n) time.
***
public class Solution {
    public int LongestConsecutive(int[] nums) {
        if (nums.Length < 2) return nums.Length;
        
        var set = new HashSet<int>(nums);
        var longest = 0;
        foreach (var n in set)
        {
            if (!set.Contains(n-1))
            {
                var length = 0;
                while (set.Contains(n+length))
                {
                    length++;
                    longest = Math.Max(longest, length);
                }
            }
        }
        
        return longest;
    }
}


## 2. Two Pointers

### [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)
A phrase is a palindrome if, after converting all uppercase letters into lowercase letters and removing all non-alphanumeric characters, it reads the same forward and backward. Alphanumeric characters include letters and numbers.

Given a string s, return true if it is a palindrome, or false otherwise.
***
public class Solution {
    public bool IsPalindrome(string s) {
        int left = 0;
        int right = s.Length - 1;

        while (left < right) {
            if (!char.IsLetterOrDigit(s[left])) {
                left++;
            } else if (!char.IsLetterOrDigit(s[right])) {
                right--;
            } else {
                if (char.ToLower(s[left]) != char.ToLower(s[right])) {
                    return false;
                }
                left++;
                right--;
            }
        }
        return true;
    }
}

### [3Sum](https://leetcode.com/problems/3sum/)
Given an integer array nums, return all the triplets [nums[i], nums[j], nums[k]] such that i != j, i != k, and j != k, and nums[i] + nums[j] + nums[k] == 0.

Notice that the solution set must not contain duplicate triplets.
***
public class Solution {
    public IList<IList<int>> ThreeSum(int[] nums) {
        List<IList<int>> res = new List<IList<int>>();
        int left, right;
        Array.Sort(nums);
        
        for(int i = 0; i < nums.Length; i++){
            if(i > 0 && nums[i] == nums[i-1]){
                continue;
            }
            
            left = i+1;
            right = nums.Length-1;
            
            while(left < right){
                if(nums[i] + nums[left] + nums[right] > 0){
                    right--;                    
                }else if(nums[i] + nums[left] + nums[right] < 0){
                    left++;
                }else {
                    res.Add(new List<int> {nums[i], nums[left], nums[right]});
                    left++;
                    while(nums[left] == nums[left-1] && left < right){
                        left++;
                    }
                }
            }
        }
        return res;
    }
}

### [Container With Most Water](https://leetcode.com/problems/container-with-most-water/)
You are given an integer array height of length n. There are n vertical lines drawn such that the two endpoints of the ith line are (i, 0) and (i, height[i]).

Find two lines that together with the x-axis form a container, such that the container contains the most water.

Return the maximum amount of water a container can store.

Notice that you may not slant the container.
***
public class Solution {
    public int MaxArea(int[] height) {
        int res = 0, area = 0, left = 0, right = height.Length-1;
        
        while (left < right){
           
            area = (Math.Min(height[left], height[right])) * (right - left);
            res = Math.Max(area, res);
            
            if(height[left] < height[right]){
                left++;
            }else{
                right--;
            }
            
        }
        return res;
    }
}


## 3 Sliding Window
### [Best Time to Buy And Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)
You are given an array prices where prices[i] is the price of a given stock on the ith day.

You want to maximize your profit by choosing a single day to buy one stock and choosing a different day in the future to sell that stock.

Return the maximum profit you can achieve from this transaction. If you cannot achieve any profit, return 0.

***

public class Solution {
    public int MaxProfit(int[] prices) {
        int maxProfit = 0;
        int minPrice = prices[0];

        for (int i = 1; i < prices.Length; i++) {
            int currPrice = prices[i];
            minPrice = Math.Min(minPrice, currPrice);
            maxProfit = Math.Max(maxProfit, currPrice - minPrice);
        }
        return maxProfit;
    }
}

### [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)
Longest Substring Without Repeating Characters
https://leetcode.com/problems/longest-substring-without-repeating-characters/

Given a string s, find the length of the longest substring without repeating characters.
public class Solution {
    public int LengthOfLongestSubstring(string s) {
        int leftPointer = 0, rightPointer = 0, maxLength = 0;
        HashSet<int> chars = new HashSet<int>();

        while (rightPointer < s.Length) {
            char currChar = s[rightPointer];
            if (chars.Contains(currChar)) { // Move left pointer until all duplicate chars removed
                chars.Remove(s[leftPointer]);
                leftPointer++;
            } else {
                chars.Add(currChar);
                maxLength = Math.Max(maxLength, rightPointer - leftPointer + 1);
                rightPointer++;
            }
        }
        return maxLength;
    }
}

### [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/)
You are given a string s and an integer k. You can choose any character of the string and change it to any other uppercase English character. You can perform this operation at most k times.

Return the length of the longest substring containing the same letter you can get after performing the above operations.
public class Solution {
    public int CharacterReplacement(string s, int k) {
        int left = 0, maxLength = 0;
        int mostFrequentLetterCount = 0; // Count of most frequent letter in the window
        int[] charCounts = new int[26]; // Counts per letter

        for (int right = 0; right < s.Length; right++) {
            charCounts[s[right] - 'A']++;
            mostFrequentLetterCount = Math.Max(mostFrequentLetterCount, charCounts[s[right] - 'A']);

            int lettersToChange = (right - left + 1) - mostFrequentLetterCount;
            if (lettersToChange > k) { // Window is invalid, decrease char count and move left pointer
                charCounts[s[left] - 'A']--;
                left++;
            }

            maxLength = Math.Max(maxLength, (right - left + 1));
        }
        return maxLength;
    }
}

### [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/)
Given two strings s and t of lengths m and n respectively, return the minimum window substring of s such that every character in t (including duplicates) is included in the window. If there is no such substring, return the empty string "".

The testcases will be generated such that the answer is unique.
***
public class Solution
{

    public string MinWindow(string s, string t)

    {
        if (string.IsNullOrEmpty(t)) return string.Empty;

        var countT = new Dictionary<char, int>();
        var window = new Dictionary<char, int>();

        foreach (var c in t)
        {
            AddCharToDictionary(c, countT);
        }

        var have = 0;
        var need = countT.Count;
        var left = 0;
        var res = new[] { -1, -1 };
        var resultLength = int.MaxValue;
        for (var right = 0; right < s.Length; right++)
        {
            var c = s[right];
            AddCharToDictionary(c, window);

            if (countT.ContainsKey(c) && window[c] == countT[c]) have++;

            while (have == need)
            {
                // update our result
                var windowSize = right - left + 1;
                if (windowSize < resultLength)
                {
                    res = new[] { left, right };
                    resultLength = windowSize;
                }

                // pop from the left of our window
                window[s[left]]--;
                if (countT.ContainsKey(s[left]) && window[s[left]] < countT[s[left]])
                {
                    have--;
                }

                left++;
            }
        }

        return resultLength == int.MaxValue
           ? string.Empty
           : s.Substring(res[0], res[1] - res[0] + 1);
    }

    private void AddCharToDictionary(char c, IDictionary<char, int> dict)
    {
        if (dict.ContainsKey(c)) dict[c]++;
        else dict.Add(c, 1);
    }
}

## 4. Stack

### [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/)
Given a string s containing just the characters '(', ')', '{', '}', '[' and ']', determine if the input string is valid.

An input string is valid if:

Open brackets must be closed by the same type of brackets.
Open brackets must be closed in the correct order.
Every close bracket has a corresponding open bracket of the same type.
***
public class Solution {
    public bool IsValid(string s) {
        var stack = new Stack<char>();
        var pairs = new Dictionary<char, char>() {
            [')'] = '(',
            [']'] = '[',
            ['}'] = '{'
        };

        foreach (char c in s) {
            if (!pairs.ContainsKey(c)) {
                stack.Push(c);
            } else if (stack.Count == 0 || stack.Pop() != pairs[c]) {
                return false;
            }
        }

        return stack.Count == 0;
    }
}

## 5. Binary Search
### [Find Minimum In Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)
Suppose an array of length n sorted in ascending order is rotated between 1 and n times. For example, the array nums = [0,1,2,4,5,6,7] might become:

[4,5,6,7,0,1,2] if it was rotated 4 times.
[0,1,2,4,5,6,7] if it was rotated 7 times.
Notice that rotating an array [a[0], a[1], a[2], ..., a[n-1]] 1 time results in the array [a[n-1], a[0], a[1], a[2], ..., a[n-2]].

Given the sorted rotated array nums of unique elements, return the minimum element of this array.

You must write an algorithm that runs in O(log n) time.
***
public class Solution {
    public int FindMin(int[] nums) {
        int left = 0, right = nums.Length - 1;
        while (left <= right) {
            if (nums[left] <= nums[right]) {
                return nums[left];
            }
            int mid = (left + right) / 2;
            if (nums[mid] >= nums[left]) {
                left = mid + 1;
            }
            else {
                right = mid;
            }
        }
        return 0;
    }
}
### [Search In Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/)
There is an integer array nums sorted in ascending order (with distinct values).

Prior to being passed to your function, nums is possibly rotated at an unknown pivot index k (1 <= k < nums.length) such that the resulting array is [nums[k], nums[k+1], ..., nums[n-1], nums[0], nums[1], ..., nums[k-1]] (0-indexed). For example, [0,1,2,4,5,6,7] might be rotated at pivot index 3 and become [4,5,6,7,0,1,2].

Given the array nums after the possible rotation and an integer target, return the index of target if it is in nums, or -1 if it is not in nums.

You must write an algorithm with O(log n) runtime complexity.
public class Solution {
    public int Search(int[] nums, int target) {
        int low = 0;
        int high = nums.Length - 1;
        
        while(low <= high) {
            var mid = (low + high) / 2;
            
            if(nums[mid] == target) {
                return mid;
            } else if(nums[low] <= nums[mid]) {
                if(target > nums[mid] ||  target < nums[low]) 
                    low = mid + 1;
                else high = mid - 1;
            } else {
                if(target < nums[mid] || target > nums[high]) 
                    high = mid - 1;
                else low = mid + 1;
            }
        }
        
        
        return -1;
    }
}

## 6. Linked List
### [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/)
Given the head of a singly linked list, reverse the list, and return the reversed list.
***
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     public int val;
 *     public ListNode next;
 *     public ListNode(int val=0, ListNode next=null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */
public class Solution
{
    public ListNode ReverseList(ListNode head)
    {
        ListNode prev = null, curr = head;

        while (curr != null)
        {
            var temp = curr.next;
            curr.next = prev;
            prev = curr;
            curr = temp;
        }
        return prev;
    }
}
### [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/)


You are given the heads of two sorted linked lists list1 and list2.

Merge the two lists in a one sorted list. The list should be made by splicing together the nodes of the first two lists.

Return the head of the merged linked list.
***
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     public int val;
 *     public ListNode next;
 *     public ListNode(int val=0, ListNode next=null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */
public class Solution {
    public ListNode MergeTwoLists(ListNode list1, ListNode list2) {
        var dummy = new ListNode();
        var tail = dummy;
        
        while(list1 is not null && list2 is not null) {
            if(list1.val < list2.val) {
                tail.next = list1;
                list1 = list1.next;
            }
            else {
                tail.next = list2;
                list2 = list2.next;
            }
            tail = tail.next;
        }
        
        if(list1 is not null)
            tail.next = list1;
        else if(list2 is not null)
            tail.next = list2;
        
        return dummy.next;
    }
}

## 7. Trees
### [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/)
Given the root of a binary tree, invert the tree, and return its root.

/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
public class Solution
{
    public TreeNode InvertTree(TreeNode root)
    {
        if (root == null) return null;

        var tmp = root.left;
        root.left = root.right;
        root.right = tmp;

        InvertTree(root.left);
        InvertTree(root.right);

        return root;
    }
}
### [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/)
Given the root of a binary tree, return its maximum depth.

A binary tree's maximum depth is the number of nodes along the longest path from the root node down to the farthest leaf node.
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
public class Solution
{
    public int MaxDepth(TreeNode root)
    {
        if (root == null) return 0;

        return 1 + Math.Max(MaxDepth(root.left), MaxDepth(root.right));
    }
}
### [Same Tree](https://leetcode.com/problems/same-tree/)
Given the roots of two binary trees p and q, write a function to check if they are the same or not.

Two binary trees are considered the same if they are structurally identical, and the nodes have the same value.
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
public class Solution {
    public bool IsSameTree(TreeNode p, TreeNode q) {
        if (p == null || q == null)
            return p == q;
        
        return
            p.val == q.val &&
            IsSameTree(p.left, q.left) &&
            IsSameTree(p.right, q.right);
    }
}
### [Subtree of Another Tree](https://leetcode.com/problems/subtree-of-another-tree/)
Given the roots of two binary trees root and subRoot, return true if there is a subtree of root with the same structure and node values of subRoot and false otherwise.

A subtree of a binary tree tree is a tree that consists of a node in tree and all of this node's descendants. The tree tree could also be considered as a subtree of itself.

/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
public class Solution {
    public bool IsSubtree(TreeNode root, TreeNode subRoot) {
        if (root == null) return root == subRoot;
        if (root.val == subRoot?.val && IsSameTree(root, subRoot)) return true;

        return IsSubtree(root.left, subRoot) || IsSubtree(root.right, subRoot);
    }

    public bool IsSameTree(TreeNode p, TreeNode q) {
        if (p == null || q == null) return p == q;

        return p.val == q.val 
            && IsSameTree(p.left, q.left) 
            && IsSameTree(p.right, q.right);
    }
}


## 8. Tries
## 9. Heap / Priority Queue
## 10. Backtracking
## 11. Graphs
## 12. Advanced Graphs
## 13. 1-D Dynamic Programming
## 14. 2-D Dynamic Programming

## 15. Bit Manipulation
### [Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/)
Write a function that takes the binary representation of an unsigned integer and returns the number of '1' bits it has (also known as the Hamming weight).

Note:

Note that in some languages, such as Java, there is no unsigned integer type. In this case, the input will be given as a signed integer type. It should not affect your implementation, as the integer's internal binary representation is the same, whether it is signed or unsigned.
In Java, the compiler represents the signed integers using 2's complement notation. Therefore, in Example 3, the input represents the signed integer. -3.
public class Solution {
    public int HammingWeight(uint n) {
        var binary = Convert.ToString(n, 2);
        var hammingWeight = 0;
        for (int i = 0; i < binary.Length; i++)
        {
            hammingWeight += binary[i] - '0';
        }
        return hammingWeight;
    }
}
[Contains Duplicate ](https://neetcode.io/problems/duplicate-integer)  	
[Valid Anagram ](https://neetcode.io/problems/is-anagram)  	
[Two Sum ](https://neetcode.io/problems/two-integer-sum)  	
[Group Anagrams ](https://neetcode.io/problems/anagram-groups)  	
Top K Frequent Elements   	
[Encode and Decode Strings ](https://neetcode.io/problems/string-encode-and-decode)  	
Product of Array Except Self   	
[Valid Sudoku ](https://neetcode.io/problems/valid-sudoku)  	
Longest Consecutive Sequence   	
[Valid Palindrome ](https://neetcode.io/problems/is-palindrome)  	
[Two Sum II Input Array Is Sorted ](https://neetcode.io/problems/two-integer-sum-ii)  	
3Sum   	
[Container With Most Water ](https://neetcode.io/problems/max-water-container)  	
Trapping Rain Water   	
[Best Time to Buy And Sell Stock ](https://neetcode.io/problems/buy-and-sell-crypto)  	
[Longest Substring Without Repeating Characters ](https://neetcode.io/problems/longest-substring-without-duplicates)  	
Longest Repeating Character Replacement   	
[Permutation In String ](https://neetcode.io/problems/permutation-string)  	
Minimum Window Substring   	
[Sliding Window Maximum ](https://neetcode.io/problems/sliding-window-maximum)  	
[Valid Parentheses ](https://neetcode.io/problems/validate-parentheses)  	
[Min Stack ](https://neetcode.io/problems/minimum-stack)  	
Evaluate Reverse Polish Notation   	
[Generate Parentheses ](https://neetcode.io/problems/generate-parentheses)  	
Daily Temperatures   	
[Car Fleet ](https://neetcode.io/problems/car-fleet)  	
Largest Rectangle In Histogram   	
[Binary Search ](https://neetcode.io/problems/binary-search)  	
[Search a 2D Matrix ](https://neetcode.io/problems/search-2d-matrix)  	
Koko Eating Bananas   	
[Find Minimum In Rotated Sorted Array ](https://neetcode.io/problems/find-minimum-in-rotated-sorted-array)  	
Search In Rotated Sorted Array   	
[Time Based Key Value Store ](https://neetcode.io/problems/time-based-key-value-store)  	
Median of Two Sorted Arrays   	
[Reverse Linked List ](https://neetcode.io/problems/reverse-a-linked-list)  	
Merge Two Sorted Lists