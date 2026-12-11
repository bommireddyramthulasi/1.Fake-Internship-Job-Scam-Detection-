# 1.Fake-Internship-Job-Scam-Detection-
By this users should be able to find fake job offer links

from urllib.parse import urlparse

def detect_fake_job():

    print("===================================")
    print("   AI JOB SCAM DETECTION SYSTEM")
    print("===================================")

    job_link = input("\nEnter Job Website Link: ")
    description = input("Enter Job Description: ").lower()

    suspicious_words = [
        "pay registration fee",
        "pay security deposit",
        "guaranteed job",
        "earn money instantly",
        "no interview",
        "limited time offer",
        "pay training fee"
    ]

    suspicious_count = 0

    # Check suspicious words
    for word in suspicious_words:
        if word in description:
            suspicious_count += 1
            print("Warning:", word, "detected")

    # Check website link
    parsed_url = urlparse(job_link)

    if parsed_url.scheme != "https":
        suspicious_count += 1
        print("Warning: Website does not use HTTPS")

    if not parsed_url.netloc:
        suspicious_count += 1
        print("Warning: Invalid website link")

    # Display result
    print("\n========== RESULT ==========")

    if suspicious_count >= 2:
        print("⚠️ POTENTIAL FAKE JOB OFFER")
    elif suspicious_count == 1:
        print("⚠️ SUSPICIOUS JOB OFFER")
    else:
        print("No obvious scam indicators found.")

    print("============================")


detect_fake_job()

## Working Process

1. User enters a job link and job description.
2. The system checks suspicious words.
3. AI analyzes the job description.
4. The system identifies possible warning signs.
5. The system displays the result and safety suggestions.
