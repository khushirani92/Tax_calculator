# Tax Calculator Using Switch Case in JavaScript

## 📌 Project Description
This project contains a JavaScript function `findTax()` that calculates the tax amount based on a person's salary.

The logic is implemented using a **switch control flow statement**.

---

## 💰 Tax Slabs

| Salary Range                  | Tax Rate |
|------------------------------|----------|
| 0 to 500000                  | 0%       |
| 500001 to 1000000            | 10%      |
| 1000001 to 1500000           | 20%      |
| Above 1500000                | 30%      |

---

## 🚀 How It Works
- The function takes `salary` as input.
- A `switch(true)` statement is used to check salary conditions.
- Based on the salary range, the correct tax rate is applied.
- The function returns the calculated tax amount.

---

## 💻 JavaScript Code

```javascript
function findTax(salary) {
    let tax = 0;

    switch (true) {
        case (salary > 0 && salary <= 500000):
            tax = 0;
            break;

        case (salary > 500000 && salary <= 1000000):
            tax = salary * 0.10;
            break;

        case (salary > 1000000 && salary <= 1500000):
            tax = salary * 0.20;
            break;

        case (salary > 1500000):
            tax = salary * 0.30;
            break;

        default:
            tax = "Invalid Salary";
    }

    return tax;
}
