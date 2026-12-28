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
            android:id="@+id/txtMainHeader"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:background="#00695C"
            android:gravity="center"
            android:padding="12dp"
            android:text="Al Hayat Clinic — Patient Transactions"
            android:textColor="#FFFFFF"
            android:textSize="18sp"
            android:textStyle="bold" />

        <EditText
            android:id="@+id/edtPatientId"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="12dp"
            android:hint="Patient ID (for Update / Delete)"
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
            android:hint="Visits (1 - 50)"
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
            android:layout_marginTop="8dp"
            android:orientation="horizontal">

            <Button
                android:id="@+id/btnView"
                android:layout_width="0dp"
                android:layout_height="wrap_content"
                android:layout_weight="1"
                android:text="VIEW" />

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
            android:layout_marginTop="8dp"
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
            android:id="@+id/txtFeeSummary"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="12dp"
            android:background="#E0F2F1"
            android:padding="10dp"
            android:text="Consultation Fee: Not Calculated"
            android:textColor="#004D40"
            android:textStyle="bold" />

        <TextView
            android:id="@+id/txtReportView"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="10dp"
            android:background="#F5F5F5"
            android:padding="10dp"
            android:text="No patient records stored yet."
            android:textColor="#212121" />
    </LinearLayout>
</ScrollView>

<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:allowBackup="true"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:fullBackupContent="@xml/backup_rules"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.ClinicManagement">

        <activity
            android:name=".SplashActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <activity
            android:name=".LoginActivity"
            android:exported="false" />

        <activity
            android:name=".RegisterActivity"
            android:exported="false" />

        <activity
            android:name=".AdminActivity"
            android:exported="false" />

        <activity
            android:name=".MainActivity"
            android:exported="false"
            android:windowSoftInputMode="adjustResize" />
    </application>

</manifest>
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
package com.example.clinicmanagement;

import android.content.ContentValues;
import android.content.Context;
import android.database.Cursor;
import android.database.sqlite.SQLiteDatabase;
import android.database.sqlite.SQLiteOpenHelper;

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
package com.example.clinicmanagement;

import java.io.OutputStream;
import java.net.HttpURLConnection;
import java.net.URL;
import java.nio.charset.StandardCharsets;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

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

        final int recordCount = count;
        txtStats.setText("Stored Patient Records: " + recordCount + " | Current Rate: " + currentRate + " OMR/visit");

        btnSaveRate.setOnClickListener(v -> {
            String raw = edtRate.getText().toString().trim();
            try {
                double rate = Double.parseDouble(raw);
                if (rate <= 0) {
                    edtRate.setError("Rate must be greater than 0");
                    return;
                }
                prefs.edit().putFloat("consultation_rate", (float) rate).apply();
                txtStats.setText("Stored Patient Records: " + recordCount + " | Current Rate: " + rate + " OMR/visit");
                Toast.makeText(this, "Consultation rate updated", Toast.LENGTH_SHORT).show();
            } catch (NumberFormatException e) {
                edtRate.setError("Enter a valid numeric rate");
            }
        });

        btnOpenTx.setOnClickListener(v ->
                startActivity(new Intent(AdminActivity.this, MainActivity.class)));
    }
}
package com.example.clinicmanagement;

import java.io.OutputStream;
import java.net.HttpURLConnection;
import java.net.URL;
import java.nio.charset.StandardCharsets;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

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
package com.example.clinicmanagement;

import android.content.Intent;
import android.content.SharedPreferences;
import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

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
package com.example.clinicmanagement;

import android.content.SharedPreferences;
import android.database.Cursor;
import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

import org.json.JSONObject;

public class MainActivity extends AppCompatActivity {

    private EditText edtPatientId, edtFirstName, edtLastName, edtVisits;
    private TextView txtFeeSummary, txtReportView;
    private DatabaseHelper dbHelper;
    private boolean isEditing = false;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        dbHelper = new DatabaseHelper(this);

        edtPatientId = findViewById(R.id.edtPatientId);
        edtFirstName = findViewById(R.id.edtFirstName);
        edtLastName = findViewById(R.id.edtLastName);
        edtVisits = findViewById(R.id.edtVisits);
        txtFeeSummary = findViewById(R.id.txtFeeSummary);
        txtReportView = findViewById(R.id.txtReportView);

        Button btnInsert = findViewById(R.id.btnInsert);
        Button btnUpdate = findViewById(R.id.btnUpdate);
        Button btnDelete = findViewById(R.id.btnDelete);
        Button btnView = findViewById(R.id.btnView);
        Button btnCalculate = findViewById(R.id.btnCalculate);
        Button btnReset = findViewById(R.id.btnReset);
        Button btnClose = findViewById(R.id.btnClose);

        setFieldsLocked(true);

        btnInsert.setOnClickListener(v -> {
            if (!isEditing) {
                setFieldsLocked(false);
                edtPatientId.setEnabled(false);
                edtPatientId.setText("");
                isEditing = true;
                Toast.makeText(this, "Enter patient details, then tap INSERT again to save", Toast.LENGTH_SHORT).show();
                return;
            }

            if (!validateInputs(false)) return;

            String first = edtFirstName.getText().toString().trim();
            String last = edtLastName.getText().toString().trim();
            int visits = Integer.parseInt(edtVisits.getText().toString().trim());

            long rowId = dbHelper.insertPatient(first, last, visits);
            if (rowId != -1) {
                edtPatientId.setText(String.valueOf(rowId));
                Toast.makeText(this, "Saved patient record #" + rowId, Toast.LENGTH_SHORT).show();
                syncToApi("POST", String.valueOf(rowId), first, last, visits);
                refreshReport();
                setFieldsLocked(true);
                isEditing = false;
            } else {
                Toast.makeText(this, "Failed to save record", Toast.LENGTH_SHORT).show();
            }
        });

        btnUpdate.setOnClickListener(v -> {
            if (!isEditing) {
                setFieldsLocked(false);
                edtPatientId.setEnabled(true);
                isEditing = true;
                Toast.makeText(this, "Enter Patient ID and updated details, then tap UPDATE", Toast.LENGTH_SHORT).show();
                return;
            }

            if (!validateInputs(true)) return;

            String id = edtPatientId.getText().toString().trim();
            String first = edtFirstName.getText().toString().trim();
            String last = edtLastName.getText().toString().trim();
            int visits = Integer.parseInt(edtVisits.getText().toString().trim());

            boolean updated = dbHelper.updatePatient(id, first, last, visits);
            if (updated) {
                Toast.makeText(this, "Updated patient #" + id, Toast.LENGTH_SHORT).show();
                syncToApi("PUT", id, first, last, visits);
                refreshReport();
                setFieldsLocked(true);
                isEditing = false;
            } else {
                Toast.makeText(this, "No record found for ID #" + id, Toast.LENGTH_SHORT).show();
            }
        });

        btnDelete.setOnClickListener(v -> {
            edtPatientId.setEnabled(true);
            String id = edtPatientId.getText().toString().trim();
            if (id.isEmpty()) {
                edtPatientId.setError("Patient ID is required to delete");
                return;
            }

            boolean deleted = dbHelper.deletePatient(id);
            if (deleted) {
                Toast.makeText(this, "Deleted record #" + id, Toast.LENGTH_SHORT).show();
                syncToApi("DELETE", id, "", "", 0);
                clearFields();
                refreshReport();
                setFieldsLocked(true);
                isEditing = false;
            } else {
                Toast.makeText(this, "Unable to delete record", Toast.LENGTH_SHORT).show();
            }
        });

        btnView.setOnClickListener(v -> refreshReport());

        btnCalculate.setOnClickListener(v -> {
            String rawVisits = edtVisits.getText().toString().trim();
            int visits;
            try {
                visits = Integer.parseInt(rawVisits);
            } catch (NumberFormatException e) {
                edtVisits.setError("Enter a valid visit count (1 - 50)");
                return;
            }

            if (visits < 1 || visits > 50) {
                edtVisits.setError("Visits must be between 1 and 50");
                return;
            }

            SharedPreferences prefs = getSharedPreferences("ClinicPrefs", MODE_PRIVATE);
            float rate = prefs.getFloat("consultation_rate", 10.0f);
            double total = visits * rate;
            txtFeeSummary.setText("Consultation Fee: " + String.format("%.2f", total) + " OMR (" + visits + " × " + rate + ")");
        });

        btnReset.setOnClickListener(v -> {
            clearFields();
            txtFeeSummary.setText("Consultation Fee: Not Calculated");
            setFieldsLocked(true);
            isEditing = false;
        });

        btnClose.setOnClickListener(v -> finish());

        refreshReport();
    }

    private void setFieldsLocked(boolean locked) {
        boolean enabled = !locked;
        edtPatientId.setEnabled(enabled);
        edtFirstName.setEnabled(enabled);
        edtLastName.setEnabled(enabled);
        edtVisits.setEnabled(enabled);
    }

    private void clearFields() {
        edtPatientId.setText("");
        edtFirstName.setText("");
        edtLastName.setText("");
        edtVisits.setText("");
    }

    private boolean validateInputs(boolean requireId) {
        if (requireId) {
            String id = edtPatientId.getText().toString().trim();
            if (id.isEmpty()) {
                edtPatientId.setError("Patient ID is required for update");
                return false;
            }
        }

        String first = edtFirstName.getText().toString().trim();
        String last = edtLastName.getText().toString().trim();
        String rawVisits = edtVisits.getText().toString().trim();

        if (first.isEmpty()) {
            edtFirstName.setError("First name is required");
            return false;
        }
        if (last.isEmpty()) {
            edtLastName.setError("Last name is required");
            return false;
        }

        int visits;
        try {
            visits = Integer.parseInt(rawVisits);
        } catch (NumberFormatException e) {
            edtVisits.setError("Enter a valid integer for visits");
            return false;
        }

        if (visits < 1 || visits > 50) {
            edtVisits.setError("Visits must be between 1 and 50");
            return false;
        }
        return true;
    }

    private void refreshReport() {
        StringBuilder sb = new StringBuilder();
        try (Cursor cursor = dbHelper.getAllPatients()) {
            if (cursor.getCount() == 0) {
                txtReportView.setText("No patient records stored yet.");
                return;
            }
            while (cursor.moveToNext()) {
                int id = cursor.getInt(cursor.getColumnIndexOrThrow("patient_id"));
                String first = cursor.getString(cursor.getColumnIndexOrThrow("firstname"));
                String last = cursor.getString(cursor.getColumnIndexOrThrow("lastname"));
                int visits = cursor.getInt(cursor.getColumnIndexOrThrow("visits"));
                sb.append("#").append(id)
                        .append(" | ").append(first).append(" ").append(last)
                        .append(" | Visits: ").append(visits)
                        .append("\n");
            }
        }
        txtReportView.setText(sb.toString().trim());
    }

    private void syncToApi(String method, String id, String first, String last, int visits) {
        try {
            JSONObject payload = new JSONObject();
            payload.put("patient_id", id);
            payload.put("firstname", first);
            payload.put("lastname", last);
            payload.put("visits", visits);

            ClinicApiClient.syncPatientPayload(method, payload.toString(), (success, message) ->
                    runOnUiThread(() -> Toast.makeText(this, message, Toast.LENGTH_SHORT).show()));
        } catch (Exception ignored) {
        }
    }

    @Override
    protected void onDestroy() {
        dbHelper.close();
        super.onDestroy();
    }
}
package com.example.clinicmanagement;

import android.content.SharedPreferences;
import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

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
package com.example.clinicmanagement;

import android.content.Intent;
import android.os.Bundle;
import android.os.Handler;
import android.os.Looper;

import androidx.appcompat.app.AppCompatActivity;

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
