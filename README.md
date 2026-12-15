COMP 30040 — TYPED SOURCE CODE FILES
ClinicManagement (Al Hayat Specialized Medical Clinic)
res/layout/activity_splash.xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#00695C"
    android:gravity="center"
    android:orientation="vertical"
    android:padding="24dp">

    <TextView
        android:id="@+id/txtSplashOrg"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:gravity="center"
        android:text="Al Hayat Specialized Medical Clinic"
        android:textColor="#FFFFFF"
        android:textSize="24sp"
        android:textStyle="bold" />

    <TextView
        android:id="@+id/txtSplashSub"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="8dp"
        android:gravity="center"
        android:text="ClinicManagement — Patient &amp; Billing System"
        android:textColor="#E0F2F1"
        android:textSize="16sp" />

    <ProgressBar
        android:id="@+id/progressSplash"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="24dp"
        android:indeterminateTint="#FFFFFF" />
</LinearLayout>
res/layout/activity_login.xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fillViewport="true">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="20dp">

        <TextView
            android:id="@+id/txtLoginHeader"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:background="#00695C"
            android:gravity="center"
            android:padding="14dp"
            android:text="Al Hayat Specialized Medical Clinic — Login"
            android:textColor="#FFFFFF"
            android:textSize="18sp"
            android:textStyle="bold" />

        <EditText
            android:id="@+id/edtLoginUsername"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="16dp"
            android:hint="Username or Staff ID"
            android:inputType="text" />

        <EditText
            android:id="@+id/edtLoginPassword"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="10dp"
            android:hint="Password"
            android:inputType="textPassword" />

        <Button
            android:id="@+id/btnLoginSubmit"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="16dp"
            android:text="LOGIN" />

        <Button
            android:id="@+id/btnGoRegister"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:text="REGISTER NEW ACCOUNT" />
    </LinearLayout>
</ScrollView>
res/layout/activity_register.xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fillViewport="true">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="20dp">

        <TextView
            android:id="@+id/txtRegisterHeader"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:background="#00695C"
            android:gravity="center"
            android:padding="14dp"
            android:text="Al Hayat Specialized Medical Clinic — Register"
            android:textColor="#FFFFFF"
            android:textSize="18sp"
            android:textStyle="bold" />

        <EditText
            android:id="@+id/edtRegFullName"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="14dp"
            android:hint="Full Name"
            android:inputType="textPersonName" />

        <EditText
            android:id="@+id/edtRegUsername"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="10dp"
            android:hint="Username"
            android:inputType="text" />

        <EditText
            android:id="@+id/edtRegRole"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="10dp"
            android:hint="Role (e.g., Receptionist / Admin)"
            android:inputType="textCapWords" />

        <EditText
            android:id="@+id/edtRegPassword"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="10dp"
            android:hint="Password (min 6 chars)"
            android:inputType="textPassword" />

        <Button
            android:id="@+id/btnRegisterSubmit"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="16dp"
            android:text="COMPLETE REGISTRATION" />
    </LinearLayout>
</ScrollView>
res/layout/activity_admin.xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fillViewport="true">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="20dp">

        <TextView
            android:id="@+id/txtAdminHeader"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:background="#00695C"
            android:gravity="center"
            android:padding="14dp"
            android:text="Al Hayat Specialized Medical Clinic — Admin"
            android:textColor="#FFFFFF"
            android:textSize="18sp"
            android:textStyle="bold" />

        <TextView
            android:id="@+id/txtAdminStats"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="12dp"
            android:background="#E0F2F1"
            android:padding="12dp"
            android:text="Admin Dashboard: Active Consultation Rate &amp; Record Summary"
            android:textColor="#004D40"
            android:textSize="15sp" />

        <EditText
            android:id="@+id/edtAdminRate"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="12dp"
            android:hint="Consultation Fee Rate per Visit (OMR, e.g., 10.0)"
            android:inputType="numberDecimal" />

        <Button
            android:id="@+id/btnSaveRate"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="10dp"
            android:text="SAVE CONSULTATION RATE" />

        <Button
            android:id="@+id/btnOpenTransactions"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:text="OPEN PATIENT &amp; TRANSACTION SCREEN" />
    </LinearLayout>
</ScrollView>
res/layout/activity_main.xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fillViewport="true">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="16dp">

        <TextView
            android:id="@+id/txtClinicHeader"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:background="#00695C"
            android:gravity="center"
            android:padding="14dp"
            android:text="Al Hayat Specialized Medical Clinic"
            android:textColor="#FFFFFF"
            android:textSize="20sp"
            android:textStyle="bold" />

        <EditText
            android:id="@+id/edtPatientId"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="10dp"
            android:hint="Patient ID (Auto on Insert / Required for Update &amp; Delete)"
            android:inputType="number" />

        <EditText
            android:id="@+id/edtFirstName"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:hint="First Name"
            android:inputType="textPersonName" />

        <EditText
            android:id="@+id/edtLastName"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:hint="Last Name"
            android:inputType="textPersonName" />

        <EditText
            android:id="@+id/edtVisits"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:hint="Consultation Visits (1 - 50)"
            android:inputType="number" />

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="12dp"
            android:orientation="horizontal">

            <Button
                android:id="@+id/btnInsert"
                android:layout_width="0dp"
                android:layout_height="wrap_content"
                android:layout_weight="1"
                android:text="INSERT" />

            <Button
                android:id="@+id/btnUpdate"
                android:layout_width="0dp"
                android:layout_height="wrap_content"
                android:layout_marginStart="6dp"
                android:layout_weight="1"
                android:text="UPDATE" />

            <Button
                android:id="@+id/btnDelete"
                android:layout_width="0dp"
                android:layout_height="wrap_content"
                android:layout_marginStart="6dp"
                android:layout_weight="1"
                android:text="DELETE" />
        </LinearLayout>

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="6dp"
            android:orientation="horizontal">

            <Button
                android:id="@+id/btnView"
                android:layout_width="0dp"
                android:layout_height="wrap_content"
                android:layout_weight="1"
                android:text="REPORT VIEW" />

            <Button
                android:id="@+id/btnCalculate"
                android:layout_width="0dp"
                android:layout_height="wrap_content"
                android:layout_marginStart="6dp"
                android:layout_weight="1"
                android:text="CALCULATE" />
        </LinearLayout>

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="6dp"
            android:orientation="horizontal">

            <Button
                android:id="@+id/btnReset"
                android:layout_width="0dp"
                android:layout_height="wrap_content"
                android:layout_weight="1"
                android:text="RESET" />

            <Button
                android:id="@+id/btnClose"
                android:layout_width="0dp"
                android:layout_height="wrap_content"
                android:layout_marginStart="6dp"
                android:layout_weight="1"
                android:text="CLOSE" />
        </LinearLayout>

        <TextView
            android:id="@+id/txtCalculation"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="10dp"
            android:background="#E0F2F1"
            android:padding="10dp"
            android:text="Consultation Fee: Not Calculated"
            android:textColor="#004D40"
            android:textSize="15sp"
            android:textStyle="bold" />

        <TextView
            android:id="@+id/txtResult"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="10dp"
            android:background="#F5F5F5"
            android:padding="12dp"
            android:text="Patient Report View"
            android:textColor="#212121"
            android:textSize="15sp" />

    </LinearLayout>
</ScrollView>
java/com/example/clinicmanagement/SplashActivity.java
package com.example.clinicmanagement;

import android.content.Intent;
import android.os.Bundle;
import android.os.Handler;
import android.os.Looper;

import androidx.appcompat.app.AppCompatActivity;

/**
 * Splash screen displaying Al Hayat Specialized Medical Clinic branding before Login.
 */
public class SplashActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_splash);

        new Handler(Looper.getMainLooper()).postDelayed(() -> {
            startActivity(new Intent(SplashActivity.this, LoginActivity.class));
            finish();
        }, 1500);
    }
}
java/com/example/clinicmanagement/LoginActivity.java
package com.example.clinicmanagement;

import android.content.Intent;
import android.content.SharedPreferences;
import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

/**
 * Staff and admin login screen with input validation and registration navigation.
 */
public class LoginActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_login);

        EditText edtUser = findViewById(R.id.edtLoginUsername);
        EditText edtPass = findViewById(R.id.edtLoginPassword);
        Button btnLogin = findViewById(R.id.btnLoginSubmit);
        Button btnGoRegister = findViewById(R.id.btnGoRegister);

        btnLogin.setOnClickListener(v -> {
            String user = edtUser.getText().toString().trim();
            String pass = edtPass.getText().toString().trim();

            if (user.isEmpty()) {
                edtUser.setError("Username is required");
                return;
            }
            if (pass.isEmpty()) {
                edtPass.setError("Password is required");
                return;
            }

            SharedPreferences prefs = getSharedPreferences("ClinicPrefs", MODE_PRIVATE);
            String savedUser = prefs.getString("reg_username", "admin");
            String savedPass = prefs.getString("reg_password", "admin123");

            if (user.equals(savedUser) && pass.equals(savedPass)) {
                Toast.makeText(this, "Welcome to Al Hayat Clinic", Toast.LENGTH_SHORT).show();
                startActivity(new Intent(LoginActivity.this, AdminActivity.class));
            } else {
                Toast.makeText(this, "Invalid credentials (default: admin / admin123)", Toast.LENGTH_SHORT).show();
            }
        });

        btnGoRegister.setOnClickListener(v ->
                startActivity(new Intent(LoginActivity.this, RegisterActivity.class)));
    }
}
java/com/example/clinicmanagement/RegisterActivity.java
package com.example.clinicmanagement;

import android.content.SharedPreferences;
import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

/**
 * User registration screen with field validation and SharedPreferences storage.
 */
public class RegisterActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_register);

        EditText edtName = findViewById(R.id.edtRegFullName);
        EditText edtUser = findViewById(R.id.edtRegUsername);
        EditText edtRole = findViewById(R.id.edtRegRole);
        EditText edtPass = findViewById(R.id.edtRegPassword);
        Button btnRegister = findViewById(R.id.btnRegisterSubmit);

        btnRegister.setOnClickListener(v -> {
            String name = edtName.getText().toString().trim();
            String user = edtUser.getText().toString().trim();
            String role = edtRole.getText().toString().trim();
            String pass = edtPass.getText().toString().trim();

            if (name.isEmpty()) {
                edtName.setError("Full name is required");
                return;
            }
            if (user.isEmpty()) {
                edtUser.setError("Username is required");
                return;
            }
            if (role.isEmpty()) {
                edtRole.setError("Role is required");
                return;
            }
            if (pass.length() < 6) {
                edtPass.setError("Password must be at least 6 characters");
                return;
            }

            SharedPreferences prefs = getSharedPreferences("ClinicPrefs", MODE_PRIVATE);
            prefs.edit()
                    .putString("reg_name", name)
                    .putString("reg_username", user)
                    .putString("reg_role", role)
                    .putString("reg_password", pass)
                    .apply();

            Toast.makeText(this, "Account registered for " + name, Toast.LENGTH_SHORT).show();
            finish();
        });
    }
}
java/com/example/clinicmanagement/AdminActivity.java
package com.example.clinicmanagement;

import android.content.Intent;
import android.content.SharedPreferences;
import android.database.Cursor;
import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

/**
 * Clinic admin screen managing consultation fee rate and launching transactions.
 */
public class AdminActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_admin);

        TextView txtStats = findViewById(R.id.txtAdminStats);
        EditText edtRate = findViewById(R.id.edtAdminRate);
        Button btnSaveRate = findViewById(R.id.btnSaveRate);
        Button btnOpenTx = findViewById(R.id.btnOpenTransactions);

        SharedPreferences prefs = getSharedPreferences("ClinicPrefs", MODE_PRIVATE);
        float currentRate = prefs.getFloat("consultation_rate", 10.0f);
        edtRate.setText(String.valueOf(currentRate));

        DatabaseHelper db = new DatabaseHelper(this);
        int count = 0;
        try (Cursor c = db.getAllPatients()) {
            count = c.getCount();
        }
        db.close();

        txtStats.setText("Stored Patient Records: " + count + " | Current Rate: " + currentRate + " OMR/visit");

        btnSaveRate.setOnClickListener(v -> {
            String raw = edtRate.getText().toString().trim();
            try {
                double rate = Double.parseDouble(raw);
                if (rate <= 0) {
                    edtRate.setError("Rate must be greater than 0");
                    return;
                }
                prefs.edit().putFloat("consultation_rate", (float) rate).apply();
                txtStats.setText("Stored Patient Records: " + count + " | Current Rate: " + rate + " OMR/visit");
                Toast.makeText(this, "Consultation rate updated", Toast.LENGTH_SHORT).show();
            } catch (NumberFormatException e) {
                edtRate.setError("Enter a valid numeric rate");
            }
        });

        btnOpenTx.setOnClickListener(v ->
                startActivity(new Intent(AdminActivity.this, MainActivity.class)));
    }
}
java/com/example/clinicmanagement/DatabaseHelper.java
package com.example.clinicmanagement;

import android.content.ContentValues;
import android.content.Context;
import android.database.Cursor;
import android.database.sqlite.SQLiteDatabase;
import android.database.sqlite.SQLiteOpenHelper;

/**
 * SQLite persistence helper (ClinicDB.db, table: patients) using parameterized queries.
 */
public class DatabaseHelper extends SQLiteOpenHelper {

    public static final String DB_NAME = "ClinicDB.db";
    public static final int DB_VERSION = 1;
    public static final String TABLE_PATIENTS = "patients";

    public DatabaseHelper(Context context) {
        super(context, DB_NAME, null, DB_VERSION);
    }

    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL("CREATE TABLE " + TABLE_PATIENTS + " ("
                + "patient_id INTEGER PRIMARY KEY AUTOINCREMENT, "
                + "firstname TEXT NOT NULL, "
                + "lastname TEXT NOT NULL, "
                + "visits INTEGER NOT NULL)");
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        db.execSQL("DROP TABLE IF EXISTS " + TABLE_PATIENTS);
        onCreate(db);
    }

    public long insertPatient(String firstName, String lastName, int visits) {
        SQLiteDatabase db = this.getWritableDatabase();
        ContentValues values = new ContentValues();
        values.put("firstname", firstName);
        values.put("lastname", lastName);
        values.put("visits", visits);
        return db.insert(TABLE_PATIENTS, null, values);
    }

    public Cursor getAllPatients() {
        SQLiteDatabase db = this.getReadableDatabase();
        return db.rawQuery("SELECT * FROM " + TABLE_PATIENTS + " ORDER BY patient_id ASC", null);
    }

    public boolean updatePatient(String patientId, String firstName, String lastName, int visits) {
        SQLiteDatabase db = this.getWritableDatabase();
        ContentValues values = new ContentValues();
        values.put("firstname", firstName);
        values.put("lastname", lastName);
        values.put("visits", visits);
        int rowsAffected = db.update(TABLE_PATIENTS, values, "patient_id = ?", new String[]{patientId});
        return rowsAffected > 0;
    }

    public boolean deletePatient(String patientId) {
        SQLiteDatabase db = this.getWritableDatabase();
        int rowsDeleted = db.delete(TABLE_PATIENTS, "patient_id = ?", new String[]{patientId});
        return rowsDeleted > 0;
    }
}
java/com/example/clinicmanagement/ClinicApiClient.java
package com.example.clinicmanagement;

import java.io.OutputStream;
import java.net.HttpURLConnection;
import java.net.URL;
import java.nio.charset.StandardCharsets;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

/**
 * RESTful web service client sending JSON payloads on a background thread.
 */
public class ClinicApiClient {

    private static final String BASE_URL = "https://api.alhayatclinic.example.com/api/patients";
    private static final ExecutorService EXECUTOR = Executors.newSingleThreadExecutor();

    public interface SyncCallback {
        void onResult(boolean success, String message);
    }

    public static void syncPatientPayload(String method, String jsonPayload, SyncCallback callback) {
        EXECUTOR.execute(() -> {
            HttpURLConnection conn = null;
            try {
                URL url = new URL(BASE_URL);
                conn = (HttpURLConnection) url.openConnection();
                conn.setRequestMethod(method);
                conn.setConnectTimeout(4000);
                conn.setReadTimeout(4000);
                conn.setRequestProperty("Content-Type", "application/json; charset=UTF-8");

                if ("POST".equals(method) || "PUT".equals(method) || "DELETE".equals(method)) {
                    conn.setDoOutput(true);
                    try (OutputStream os = conn.getOutputStream()) {
                        os.write(jsonPayload.getBytes(StandardCharsets.UTF_8));
                    }
                }

                int code = conn.getResponseCode();
                if (callback != null) {
                    callback.onResult(code >= 200 && code < 300, "Web Service HTTP " + code);
                }
            } catch (Exception ex) {
                if (callback != null) {
                    callback.onResult(false, "Saved locally in SQLite (Web service offline/unreachable)");
                }
            } finally {
                if (conn != null) {
                    conn.disconnect();
                }
            }
        });
    }
}
java/com/example/clinicmanagement/MainActivity.java
package com.example.clinicmanagement;

import android.content.SharedPreferences;
import android.database.Cursor;
import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

/**
 * Transaction and patient CRUD screen enforcing disabled fields on open until update/action
 * is triggered, input validation, fee calculation, Reset, Report View, Delete, and Close.
 */
public class MainActivity extends AppCompatActivity {

    private EditText edtPatientId, edtFirstName, edtLastName, edtVisits;
    private TextView txtCalculation, txtResult;
    private DatabaseHelper db;
    private boolean updateModeUnlocked = false;
    private double consultationRate = 10.0;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        db = new DatabaseHelper(this);
        SharedPreferences prefs = getSharedPreferences("ClinicPrefs", MODE_PRIVATE);
        consultationRate = prefs.getFloat("consultation_rate", 10.0f);

        edtPatientId = findViewById(R.id.edtPatientId);
        edtFirstName = findViewById(R.id.edtFirstName);
        edtLastName = findViewById(R.id.edtLastName);
        edtVisits = findViewById(R.id.edtVisits);
        txtCalculation = findViewById(R.id.txtCalculation);
        txtResult = findViewById(R.id.txtResult);

        Button btnInsert = findViewById(R.id.btnInsert);
        Button btnUpdate = findViewById(R.id.btnUpdate);
        Button btnDelete = findViewById(R.id.btnDelete);
        Button btnView = findViewById(R.id.btnView);
        Button btnCalculate = findViewById(R.id.btnCalculate);
        Button btnReset = findViewById(R.id.btnReset);
        Button btnClose = findViewById(R.id.btnClose);

        // Upon opening the UI, input fields are not enabled until update/edit is triggered
        setFormFieldsEnabled(false);

        btnInsert.setOnClickListener(v -> {
            if (!edtFirstName.isEnabled()) {
                setFormFieldsEnabled(true);
                edtPatientId.setEnabled(false);
                Toast.makeText(this, "Enter First Name, Last Name, and Visits (1-50), then tap INSERT", Toast.LENGTH_SHORT).show();
                return;
            }
            if (!validatePatientFields()) return;

            String fn = edtFirstName.getText().toString().trim();
            String ln = edtLastName.getText().toString().trim();
            int visits = Integer.parseInt(edtVisits.getText().toString().trim());

            long newId = db.insertPatient(fn, ln, visits);
            if (newId != -1) {
                String json = "{\"id\":" + newId + ",\"firstname\":\"" + fn + "\",\"lastname\":\"" + ln + "\",\"visits\":" + visits + "}";
                ClinicApiClient.syncPatientPayload("POST", json, (ok, msg) ->
                        runOnUiThread(() -> Toast.makeText(this, "Inserted ID " + newId + " (" + msg + ")", Toast.LENGTH_SHORT).show()));
                resetFields();
                setFormFieldsEnabled(false);
                updateModeUnlocked = false;
                viewReport();
            } else {
                Toast.makeText(this, "Insert failed", Toast.LENGTH_SHORT).show();
            }
        });

        btnUpdate.setOnClickListener(v -> {
            if (!updateModeUnlocked) {
                setFormFieldsEnabled(true);
                updateModeUnlocked = true;
                Toast.makeText(this, "Fields unlocked: Enter Patient ID and updated details, then tap UPDATE again", Toast.LENGTH_LONG).show();
                return;
            }
            if (!validateId() || !validatePatientFields()) return;

            String id = edtPatientId.getText().toString().trim();
            String fn = edtFirstName.getText().toString().trim();
            String ln = edtLastName.getText().toString().trim();
            int visits = Integer.parseInt(edtVisits.getText().toString().trim());

            boolean updated = db.updatePatient(id, fn, ln, visits);
            if (updated) {
                String json = "{\"id\":" + id + ",\"firstname\":\"" + fn + "\",\"lastname\":\"" + ln + "\",\"visits\":" + visits + "}";
                ClinicApiClient.syncPatientPayload("PUT", json, null);
                Toast.makeText(this, "Patient ID " + id + " updated", Toast.LENGTH_SHORT).show();
                resetFields();
                setFormFieldsEnabled(false);
                updateModeUnlocked = false;
                viewReport();
            } else {
                Toast.makeText(this, "Patient ID not found", Toast.LENGTH_SHORT).show();
            }
        });

        btnDelete.setOnClickListener(v -> {
            if (!edtPatientId.isEnabled()) {
                edtPatientId.setEnabled(true);
                Toast.makeText(this, "Enter Patient ID to delete, then tap DELETE again", Toast.LENGTH_SHORT).show();
                return;
            }
            if (!validateId()) return;

            String id = edtPatientId.getText().toString().trim();
            boolean deleted = db.deletePatient(id);
            if (deleted) {
                String json = "{\"id\":" + id + "}";
                ClinicApiClient.syncPatientPayload("DELETE", json, null);
                Toast.makeText(this, "Patient ID " + id + " deleted", Toast.LENGTH_SHORT).show();
                resetFields();
                setFormFieldsEnabled(false);
                updateModeUnlocked = false;
                viewReport();
            } else {
                Toast.makeText(this, "Patient ID not found", Toast.LENGTH_SHORT).show();
            }
        });

        btnView.setOnClickListener(v -> viewReport());

        btnCalculate.setOnClickListener(v -> {
            String rawVisits = edtVisits.getText().toString().trim();
            int visits;
            try {
                visits = Integer.parseInt(rawVisits);
            } catch (NumberFormatException e) {
                edtVisits.setEnabled(true);
                edtVisits.setError("Enter valid consultation visits (1 - 50)");
                txtCalculation.setText("Error: Invalid visit count for fee calculation.");
                return;
            }
            if (visits < 1 || visits > 50) {
                edtVisits.setEnabled(true);
                edtVisits.setError("Visits must be between 1 and 50");
                txtCalculation.setText("Error: Consultation visits must be between 1 and 50.");
                return;
            }
            double totalFee = visits * consultationRate;
            txtCalculation.setText(String.format("Total Fee = %d visits * %.2f OMR = %.2f OMR", visits, consultationRate, totalFee));
        });

        btnReset.setOnClickListener(v -> {
            resetFields();
            setFormFieldsEnabled(false);
            updateModeUnlocked = false;
            Toast.makeText(this, "Fields reset", Toast.LENGTH_SHORT).show();
        });

        btnClose.setOnClickListener(v -> finishAffinity());
    }

    private void setFormFieldsEnabled(boolean enabled) {
        edtPatientId.setEnabled(enabled);
        edtFirstName.setEnabled(enabled);
        edtLastName.setEnabled(enabled);
        edtVisits.setEnabled(enabled);
    }

    private boolean validatePatientFields() {
        String fn = edtFirstName.getText().toString().trim();
        String ln = edtLastName.getText().toString().trim();
        if (fn.isEmpty()) {
            edtFirstName.setError("First name is required");
            return false;
        }
        if (ln.isEmpty()) {
            edtLastName.setError("Last name is required");
            return false;
        }
        try {
            int visits = Integer.parseInt(edtVisits.getText().toString().trim());
            if (visits < 1 || visits > 50) {
                edtVisits.setError("Enter visits between 1 and 50");
                return false;
            }
            return true;
        } catch (NumberFormatException e) {
            edtVisits.setError("Enter a valid number (1 - 50)");
            return false;
        }
    }

    private boolean validateId() {
        try {
            int id = Integer.parseInt(edtPatientId.getText().toString().trim());
            if (id > 0) return true;
        } catch (NumberFormatException ignored) {
        }
        edtPatientId.setError("Enter a valid positive Patient ID");
        return false;
    }

    private void viewReport() {
        StringBuilder sb = new StringBuilder();
        try (Cursor c = db.getAllPatients()) {
            while (c.moveToNext()) {
                sb.append("ID: ").append(c.getInt(0))
                        .append(" | Name: ").append(c.getString(1)).append(" ").append(c.getString(2))
                        .append(" | Visits: ").append(c.getInt(3))
                        .append("\n");
            }
        }
        txtResult.setText(sb.length() == 0 ? "No Patient Records Found" : sb.toString().trim());
    }

    private void resetFields() {
        edtPatientId.setText("");
        edtFirstName.setText("");
        edtLastName.setText("");
        edtVisits.setText("");
        edtPatientId.setError(null);
        edtFirstName.setError(null);
        edtLastName.setError(null);
        edtVisits.setError(null);
        txtCalculation.setText("Consultation Fee: Not Calculated");
    }

    @Override
    protected void onDestroy() {
        db.close();
        super.onDestroy();
    }
}
