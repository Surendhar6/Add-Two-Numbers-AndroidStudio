# Add-Two-Numbers-AndroidStudio

### Date: 11-09-2025 
### Reg. No.: 212222110049

## **Aim:**

To develop a simple Android application using Java in Android Studio that takes two numbers as input and displays their sum when the user clicks a button.

## **Tools Used:**

* Android Studio (IDE)
* Java Programming Language
* XML for Layout Design
* Android Emulator / Physical Device
* 
## **App Overview:**

The project demonstrates basic Android concepts including:

* Layout design using **ConstraintLayout**
* UI components such as **EditText**, **Button**, and **TextView**
* Handling user input
* Implementing **onClickListener** for button actions
* Displaying results dynamically on the screen


## **Algorithm / Procedure:**

1. **Open Android Studio:**
   Create a new Android project named *Add Two Numbers* with an empty activity.

2. **Design the User Interface:**

   * Open `activity_main.xml`.
   * Add two **EditText** fields for user input.
   * Add a **Button** labeled “Add”.
   * Add two **TextView** elements to display the result.

3. **Define String Resources:**

   * In `res/values/strings.xml`, add all text strings used in the layout (labels, hints, button text).

4. **Write the Java Code:**

   * In `MainActivity.java`, get references to all the UI components using `findViewById()`.
   * Add a click listener to the button.
   * Inside the listener, read values from the input fields, convert them to numbers, calculate the sum, and display the result in a `TextView`.

5. **Run the Application:**

   * Connect a device or start an emulator.
   * Build and run the project.
   * Enter two numbers and press the “Add” button to view the sum.


## **Code Implementation**

### **MainActivity.java**
```java
package com.example.add_two_numbers;

import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;

import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    EditText number1, number2;
    Button addButton;
    TextView resultLabel, resultValue;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        number1 = findViewById(R.id.first_number);
        number2 = findViewById(R.id.second_number);
        addButton = findViewById(R.id.button);
        resultLabel = findViewById(R.id.result);
        resultValue = findViewById(R.id.result_value);

        addButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                double num1 = Double.parseDouble(number1.getText().toString());
                double num2 = Double.parseDouble(number2.getText().toString());
                double sum = num1 + num2;
                resultValue.setText(String.valueOf(sum));

                resultLabel.setVisibility(View.VISIBLE);
                resultValue.setVisibility(View.VISIBLE);
            }
        });
    }
}
```

### **activity_main.xml**
```
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <TextView
        android:id="@+id/textView1"
        android:layout_width="150dp"
        android:layout_height="48dp"
        android:text="@string/first_textView"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <EditText
        android:id="@+id/first_number"
        android:layout_width="150dp"
        android:layout_height="48dp"
        android:hint="@string/first_number_hint"
        android:inputType="number"
        app:layout_constraintStart_toEndOf="@id/textView1"
        app:layout_constraintTop_toTopOf="parent" />

    <TextView
        android:id="@+id/textView2"
        android:layout_width="150dp"
        android:layout_height="48dp"
        android:text="@string/second_textView"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/textView1" />

    <EditText
        android:id="@+id/second_number"
        android:layout_width="175dp"
        android:layout_height="48dp"
        android:hint="@string/second_number_hint"
        android:inputType="number"
        app:layout_constraintStart_toEndOf="@id/textView2"
        app:layout_constraintTop_toBottomOf="@id/first_number" />

    <Button
        android:id="@+id/button"
        android:layout_width="139dp"
        android:layout_height="57dp"
        android:text="@string/Button_value"
        app:layout_constraintTop_toBottomOf="@id/textView2"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

    <TextView
        android:id="@+id/result"
        android:layout_width="150dp"
        android:layout_height="40dp"
        android:text="@string/result"
        android:visibility="gone"
        app:layout_constraintTop_toBottomOf="@id/button"
        app:layout_constraintStart_toStartOf="parent" />

    <TextView
        android:id="@+id/result_value"
        android:layout_width="150dp"
        android:layout_height="40dp"
        android:visibility="gone"
        app:layout_constraintStart_toEndOf="@id/result"
        app:layout_constraintTop_toTopOf="@id/result" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

### **strings.xml**
(Add the code along with the code present in string.xml)
```
<resources>
    <string name="app_name">Add Two Numbers</string>
    <string name="first_textView">Enter First Number:</string>
    <string name="first_number_hint">First Number</string>
    <string name="second_textView">Enter Second Number:</string>
    <string name="second_number_hint">Second Number</string>
    <string name="Button_value">Add</string>
    <string name="result">Result:</string>
</resources>
```

## **Output:**
<img width="1919" height="1023" alt="image" src="https://github.com/user-attachments/assets/5c6100ba-e1e6-4a08-b5b8-656a5697c670" />

<img width="696" height="934" alt="image" src="https://github.com/user-attachments/assets/aec204b7-5344-4981-870d-eba33facdea2" />

## **Result:**

Thus, a simple Android application was developed successfully to take two numeric inputs and display their sum using Java and Android Studio.
