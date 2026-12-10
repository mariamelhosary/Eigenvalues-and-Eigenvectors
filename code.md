import sympy as sp
def to_superscript(num: int) -> str:
    superscripts = str.maketrans("0123456789-", "⁰¹²³⁴⁵⁶⁷⁸⁹⁻")
    return str(num).translate(superscripts)
def format_polynomial_unicode(poly_expr, var_symbol="λ") -> str:
    poly = sp.Poly(sp.expand(poly_expr), sp.Symbol("lambda"))
    coeffs = poly.all_coeffs()
    deg = len(coeffs) - 1
    terms = []
    for idx, coeff in enumerate(coeffs):
        power = deg - idx
        if coeff == 0:
            continue
        sign = "-" if coeff < 0 else "+"
        abs_coeff = abs(coeff)
        if power == 0:
            term_str = f"{abs_coeff}"
        elif power == 1:
            coeff_str = "" if abs_coeff == 1 else f"{abs_coeff}"
            term_str = f"{coeff_str}{var_symbol}"
        else:
            coeff_str = "" if abs_coeff == 1 else f"{abs_coeff}"
            term_str = f"{coeff_str}{var_symbol}{to_superscript(power)}"

        if not terms:
            terms.append(f"-{term_str}" if sign == "-" else term_str)
        else:
            terms.append(f" {sign} {term_str}")
    return "".join(terms) if terms else "0"
def main():
    # 1. Ask for matrix size (n x n)
    n = int(input("Enter the size n of the square matrix (n x n): "))
    # 2. Ask for matrix elements row by row
    print(f"Enter the {n} rows ({n} numbers per row, separated by spaces):")
    rows = []
    for i in range(n):
        while True:
            parts = input(f"Row {i + 1}: ").strip().split()
            if len(parts) == n:
                rows.append([sp.Rational(x) for x in parts])
                break
            print(f"Please enter exactly {n} values.")
    A = sp.Matrix(rows)
    lam = sp.Symbol("lambda")
    I = sp.eye(n)
    # 3. Print the matrix
    print("\n--- Matrix A ---")
    sp.pprint(A)
    # 4. Characteristic equation: det(A - λI) = 0
    char_poly = sp.expand((A - lam * I).det())
    pretty_eq = f"{format_polynomial_unicode(char_poly, 'λ')} = 0"
    print("\n--- Characteristic Equation ---")
    print(pretty_eq)
    # 5. Eigenvalues
    print("\n--- Eigenvalues ---")
    evals = A.eigenvals()
    for val in evals.keys():
        print(f"λ = {val}")
    # 6. Eigenvectors
    print("\n--- Eigenvectors ---")
    evecs = A.eigenvects()
    vec_num = 1
    for val, _, basis in evecs:
        print(f"\nFor λ = {val}:")
        for vec in basis:
            print(f"Eigenvector v{vec_num}:")
            sp.pprint(vec)
            vec_num += 1
if __name__ == "__main__":
    main()
