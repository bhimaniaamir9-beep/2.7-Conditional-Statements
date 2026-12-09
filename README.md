# 2.7-Conditional-Statements
1. Check Spotify Listening Time (> 120 Minutes)
Use if and else to check whether listening time is strictly above 120 minutes:

Python
listening_minutes = int(input("Enter Spotify listening time (in minutes): "))

if listening_minutes > 120:
    print("Time for a break!")
else:
    print("Keep enjoying your music!")
2. Check Zomato Order Amount for Free Delivery (> ₹500)
Prompt the user for the order amount (using float so decimal amounts like 549.50 also work) and check if it is above 500:

Python
order_amount = float(input("Enter your Zomato order amount (₹): "))

if order_amount > 500:
    print("Eligible for free delivery")
else:
    print("Delivery charges apply")
3. Flipkart Cart Discount Tiers
Use if, elif, and else so each discount tier is checked cleanly in order:

Python
cart_value = float(input("Enter your Flipkart cart value (₹): "))

if cart_value > 2000:
    print("You get a 10% discount")
elif cart_value >= 1000:
    print("You get a 5% discount")
else:
    print("No discount")
4. IPL Fantasy Points Tier Classification
Use an if / elif / elif / else chain (or nested if/else inside branches) to cover every score range without gaps:

Python
points = int(input("Enter your IPL fantasy points: "))

if points > 500:
    print("Superstar")
elif points >= 300:
    print("Pro Player")
elif points >= 100:
    print("Casual Player")
else:
    print("Newbie")
(If your assignment specifically wants nested if/else blocks rather than a flat elif chain, you can nest the lower checks inside the else branch—for example, checking points > 500 first, and inside else checking points >= 300, and inside that else checking points >= 100.)

1. Boundary Conditions (Off-by-One Edge Cases)
A boundary condition is an exact cutoff value where behavior switches from one branch or rule to another. Off-by-one mistakes happen when you use < instead of <=, or > instead of >=, right on the threshold.

Strict vs. inclusive bounds:

amount > 500 is False at 500 and True at 500.01 (or 501).

amount >= 500 is True at 500.

Why testing boundaries matters: Always test inputs below, equal to, and above every threshold (for example, 99, 100, 101 for a 100-point cutoff).

Python
score = 100
print(score > 100)   # False (strictly above 100)
print(score >= 100)  # True  (100 or above)
2. Chained Comparisons
Python lets you link multiple comparison operators into a single expression, such as 100 <= points <= 299.

How it works: a <= b <= c is equivalent to (a <= b) and (b <= c), except b is evaluated only once—avoiding repeated evaluation or side effects if b is a function call.

Works across different operators: You can chain <, <=, >, >=, ==, !=, in, and not in (for example, 0 < x < 10 or a == b == c).

Watch out for mismatched direction: Writing 300 <= points <= 500 is clear and natural; make sure both inequalities point in a consistent direction so the range makes sense.

Python
points = 250

if points > 500:
    tier = "Superstar"
elif 300 <= points <= 500:
    tier = "Pro Player"
elif 100 <= points <= 299:
    tier = "Casual Player"
else:
    tier = "Newbie"

print(tier)  # Casual Player
3. Combining Conditions with and, or, and not
Logical operators combine boolean expressions and follow a clear precedence order: not is evaluated first, then and, then or (use parentheses (...) whenever you want to make grouping explicit).

and: Returns True only when both sides are truthy; short-circuits (skips the right side) if the left side is falsy.

or: Returns True if at least one side is truthy; short-circuits (skips the right side) if the left side is truthy.

not: Inverts the truthiness of a single condition (not True -> False, not False -> True).

Python
has_membership = True
cart_total = 1200
is_banned = False

# 'and' and 'or' combined with parentheses for clarity
free_shipping = (cart_total >= 1000 or has_membership) and not is_banned
print("Free shipping:", free_shipping)  # True
Short-Circuit Guard Pattern
Short-circuiting with and is useful when a second check depends on a first check succeeding—such as verifying a value is not None or a list is non-empty before accessing an element:

Python
items = []

# Safe: 'len(items) > 0' is False, so 'items[0]' is never evaluated
if len(items) > 0 and items[0] == "Pizza":
    print("First item is Pizza")

1. Common Off-by-One Bugs in Grading LogicSuppose "A" requires >= 90 and "B" requires 80 to 89:Python# BUGGY: 90 falls into "B" because of strictly greater than '>'
def grade_buggy_strict(score):
    if score > 90:
        return "A"
    elif score > 80:
        return "B"
    else:
        return "C"
What goes wrong: A student scoring 90 gets "B" instead of "A", and 80 gets "C" instead of "B".Fix: Use >= on descending thresholds so exact cutoff scores match their intended tier:Pythondef grade_fixed(score):
    if score >= 90:
        return "A"
    elif score >= 80:
        return "B"
    else:
        return "C"
2. Common Off-by-One Bugs in Discount LogicSuppose orders of >= 500 get free delivery (0 fee) and orders below 500 pay 40:Python# BUGGY: order of 500 still pays delivery fee
def delivery_fee_buggy(amount):
    if amount > 500:
        return 0
    else:
        return 40
Another classic mistake is wrong elif ordering when checking ascending thresholds:Python# BUGGY: 2500 matches ">= 1000" first and never reaches ">= 2000"
def discount_buggy_order(amount):
    if amount >= 1000:
        return 0.05
    elif amount >= 2000:
        return 0.10
    return 0.0
What goes wrong: Any cart of 2000 or more only gets 5% instead of 10%.Fix: Check the highest threshold first (or use explicit bounds):Pythondef discount_fixed(amount):
    if amount >= 2000:
        return 0.10
    elif amount >= 1000:
        return 0.05
    return 0.0
3. How to Test Boundary ConditionsFor every cutoff value $T$ (such as 80, 90, 500, 1000, 2000), test three inputs:Just below the boundary: $T - 1$ (for integers) or $T - 0.01$ (for currency/floats).Exact boundary: $T$.Just above the boundary: $T + 1$ (for integers) or $T + 0.01$ (for currency/floats).You can verify boundaries quickly with assert statements or unittest / pytest:Pythondef test_boundaries():
    # Grading boundaries at 80 and 90
    assert grade_fixed(79) == "C"
    assert grade_fixed(80) == "B"
    assert grade_fixed(81) == "B"
    assert grade_fixed(89) == "B"
    assert grade_fixed(90) == "A"
    assert grade_fixed(91) == "A"

    # Discount boundaries at 1000 and 2000
    assert discount_fixed(999) == 0.0
    assert discount_fixed(1000) == 0.05
    assert discount_fixed(1001) == 0.05
    assert discount_fixed(1999) == 0.05
    assert discount_fixed(2000) == 0.10
    assert discount_fixed(2001) == 0.10

    print("All boundary checks passed.")


test_boundaries()
Extra Tip for Currency & FloatsWhen comparing decimal prices or percentages, watch out for binary float representation (for example, 0.1 + 0.2 being 0.30000000000000004 in IEEE 754 floating point). For exact money math, use Python's decimal.Decimal (Decimal("500.00")) or integer paise/cents.

1. Always Pass Strings to Decimal(...), Not Floats
If you pass a float literal into Decimal(0.1), the Decimal captures the underlying binary float approximation (0.10000000000000000555...). Always pass a string (Decimal("0.1")) for exact decimal values:

Python
from decimal import Decimal, ROUND_HALF_UP

# Avoid: Decimal(0.1)  -> captures binary float inaccuracy
# Prefer: Decimal("0.1") -> exact base-10 representation
print(Decimal("0.1") + Decimal("0.2"))  # Decimal('0.3')
2. Exact Cart Subtotal, Discount, and Rounding
Use .quantize(Decimal("0.01"), rounding=ROUND_HALF_UP) to round monetary amounts to two decimal places (0.01) using standard half-up rounding:

Python
from decimal import Decimal, ROUND_HALF_UP


def money(value):
    """Round a Decimal value to 2 decimal places using standard half-up rounding."""
    return value.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)


def calculate_order_total(item_prices):
    """Compute subtotal, tier discount, and final payable amount with Decimal."""
    subtotal = sum((Decimal(str(price)) for price in item_prices), Decimal("0.00"))

    if subtotal >= Decimal("2000.00"):
        discount_rate = Decimal("0.10")
    elif subtotal >= Decimal("1000.00"):
        discount_rate = Decimal("0.05")
    else:
        discount_rate = Decimal("0.00")

    discount_amount = money(subtotal * discount_rate)
    final_total = money(subtotal - discount_amount)

    return {
        "subtotal": money(subtotal),
        "discount_rate": discount_rate,
        "discount_amount": discount_amount,
        "final_total": final_total,
    }


summary = calculate_order_total(["199.99", "349.50", "550.51"])
for label, val in summary.items():
    print(f"{label}: {val}")
3. Why Decimal Prevents Boundary Bugs on Currency
With float, a sum that should equal 1000.00 can occasionally evaluate to 999.9999999999999 after repeated additions or multiplications, causing a >= 1000 check to fail unexpectedly. Because Decimal stores exact base-10 digits, threshold checks like subtotal >= Decimal("1000.00") behave predictably.
