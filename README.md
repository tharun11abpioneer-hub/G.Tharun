num_students = 30
student_scores = []

print(f"Please enter the scores for {num_students} students:")
for i in range(num_students):
    while True:
        try:
            score = float(input(f"Enter score for student {i+1}: "))
            student_scores.append(score)
            break
        except ValueError:
            print("Invalid input. Please enter a numerical score.")

# Calculate the average score
if student_scores:
    average_score = sum(student_scores) / len(student_scores)
    print(f"\nThe average score for {num_students} students is: {average_score:.2f}")
else:
    print("No scores were entered.")num_students = 30
student_scores = []

print(f"Please enter the scores for {num_students} students:")
for i in range(num_students):
    while True:
        try:
            score = float(input(f"Enter score for student {i+1}: "))
            student_scores.append(score)
            break
        except ValueError:
            print("Invalid input. Please enter a numerical score.")

# Calculate the average score
if student_scores:
    average_score = sum(student_scores) / len(student_scores)
    print(f"\nThe average score for {num_students} students is: {average_score:.2f}")
else:
    print("No scores were entered.")
