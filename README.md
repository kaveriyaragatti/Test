My First Github repository
Feature branch practice
cat << 'EOF' > cgpa_calc.py
n = int(input("Enter number of subjects: "))
total_points = 0
total_credits = 0

for i in range(n):
    grade = float(input(f"Enter grade point for subject {i+1}: "))
    credit = float(input(f"Enter credits for subject {i+1}: "))
    total_points += grade * credit
    total_credits += credit

cgpa = total_points / total_credits
print(f"Your CGPA is: {cgpa:.2f}")
EOF
