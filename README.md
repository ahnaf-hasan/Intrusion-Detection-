🛡️ Intrusion Detection as a Binary Classification Problem

In this project, we approach the Intrusion Detection task as a Binary Classification problem.

🔍 Problem Setup

We convert the original multi-class intrusion dataset into two classes:

Positive Class:
All points belonging to the "Normal" class — representing safe or legitimate connections.

Negative Class:
All points belonging to the other 22 intrusion-related classes — representing malicious or abnormal connections.

🎯 Why Binary Classification?

Organizations are primarily concerned about distinguishing between:

Normal (Safe) connections, and

Bad (Malicious) connections.

Correctly identifying this distinction is far more important than distinguishing among the different types of malicious attacks.
A misclassified bad connection (marked as normal) can gain unauthorized access to an internal network and potentially cause a security threat.

🧩 Target Variable

Target is the final column in the dataset, which we aim to predict in this binary classification task.