# PrimeForge MathLab 🔢

**An interactive number theory explorer with step-by-step mathematical solutions.**

PrimeForge MathLab is a browser-based educational toolkit for exploring number theory algorithms. Enter mathematical inputs, select a tool, and follow the intermediate steps used to reach the result.

## ✨ Features

- **GCD and Extended GCD:** Compute the greatest common divisor and Bézout coefficients.
- **Primality Testing:** Check whether an integer is prime using trial division.
- **Prime Factorization:** Explore the prime factors of an integer.
- **Modular Exponentiation:** Calculate powers modulo an integer using repeated squaring.
- **Linear Congruences:** Solve equations of the form `ax ≡ b (mod m)`.
- **Chinese Remainder Theorem:** Solve systems with pairwise-coprime moduli, with exact integer arithmetic.
- **Euler's Totient Function:** Calculate `φ(n)` using prime factorization.
- **Fermat's Little Theorem:** Examine the theorem's conditions and modular result.
- **Wilson's Theorem:** Explore the factorial-based primality criterion.
- **Legendre and Jacobi Symbols:** Investigate quadratic-residue concepts.
- **Linear Diophantine Equations:** Find integer solutions to `ax + by = c`.

## 🎯 Why this project?

Many mathematical calculators show only the final answer. PrimeForge MathLab focuses on the reasoning process by displaying intermediate calculations alongside the result.

The project is designed for students learning number theory, modular arithmetic, and fundamental mathematical algorithms.

## 🛠️ Technology Stack

- **HTML5** for structure
- **CSS3** for layout, responsive styling, and visual design
- **Vanilla JavaScript** for interactive controls and mathematical algorithms
- **Google Fonts** for typography

No framework or build step is required for the current version.

## 🚀 Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/MithravindaU/primeforge-mathlab.git
   ```

2. Open the project folder.

3. Open `number-theory-explorer.html` in a modern web browser.

You can also use a local development server if you prefer.


## Input and calculation notes

- Inputs must be whole numbers. The interface currently accepts values from **−10,000,000 to 10,000,000** to keep JavaScript number-based calculations within a practical safe range.
- Modular exponentiation requires a non-negative exponent and a positive modulus. Its modulus is limited to **94,906,265** for exact number arithmetic.
- The Chinese Remainder Theorem calculator checks that all moduli are pairwise coprime and uses JavaScript `BigInt` for the combined calculation.
- The Jacobi symbol requires an odd denominator greater than 1. The Legendre symbol requires an odd prime denominator.
- Wilson's Theorem is capped at `p ≤ 200` because its factorial demonstration grows quickly.
- Prime factorization and trial-division primality testing are educational demonstrations, not optimized algorithms for very large integers.

## Current limitations

This is a client-side learning project. It does not use a backend or store user calculations. The calculations have been hardened for common edge cases, but a full automated test suite and cross-browser accessibility review have not yet been completed.

## 🧠 Concepts Demonstrated

- Euclidean and Extended Euclidean Algorithms
- Trial-division primality testing
- Prime factorization
- Binary exponentiation
- Modular arithmetic and congruences
- Chinese Remainder Theorem
- Euler's totient function
- Quadratic residues and number-theoretic symbols
- Integer solutions to linear Diophantine equations
- Interactive browser-based interface design

## 🗺️ Future Improvements

- Add automated browser-based tests for mathematical algorithms and edge cases.
- Continue improving validation and error messages for invalid inputs.
- Add a dedicated algorithm layer so calculations can be tested independently of the interface.
- Add worked examples and concise explanations of the underlying theorems.
- Add a testable live demo and screenshots.
- Improve keyboard accessibility and mobile usability.
- Separate mathematical logic from the user interface as the project grows.

## 👩‍💻 Author

**Mithravinda U**

GitHub: [@MithravindaU](https://github.com/MithravindaU)

## 📄 License

No license is currently specified. Add a license file if you decide how you want others to use, modify, and distribute the project.
