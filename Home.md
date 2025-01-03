
## Technical Documentation: Scheduling Feature Plugin

### Overview
The Scheduling Feature Plugin for Mautic provides functionality for:

- **Data Import**: Users can upload CSV files, map columns to database fields, and schedule data imports.
- **Job Queue Processing**: Handles file processing and importing data into the database in batches.
- **Data Scheduling & Transfer**: Scheduled movement of data rows between tables.

---

### Features
1. **Custom Import**:
   - Upload CSV files.
   - Map CSV headers to database fields dynamically.
   - Assign ownership to imported data.
2. **Job Queue Processing**:
   - Queued jobs ensure sequential and safe data imports.
   - Batch processing with error handling.
3. **Scheduled Data Transfers**:
   - Moves data rows from `customleads` to `leads` table.
   - Handles rows based on configurable schedules.

---

### Directory Structure
```
SchedulingFeatureBundle/
├── Command/                    # Symfony CLI commands
│   ├─ ProcessQueueCommand.php
│   └─ TransferDataCommand.php
├── Config/                     # Plugin configuration
│   └─ config.php
├── Controller/                 # Controllers for managing views and actions
│   └─ ImportController.php
├── Model/                      # Model for validating import data
│   └─ SchedulingFeatureModel.php
├── Resources/                  # Resources and assets
│   ├─ config/                 # Plugin configuration files
│   ├─ schedules/              # Schedule tracking files
│   │   ├─ execution_counter.txt
│   │   ├─ schedule.txt
│   │   └─ sent_schedules.txt
│   ├─ uploads/                # Upload directory for CSV files
│   │   ├─ sample.csv
│   │   ├─ debug.log
│   │   └─ import_errors.log
│   └─ views/                  # Views for UI templates
│       └─ Import/
│           ├─ index.html.php
│           └─ map.html.php
├── SchedulingFeatureBundle.php # Main bundle file for setup
└── .idea/                      # IDE settings (optional)
```

---

### Installation
1. **Setup**:
   - Place the `SchedulingFeatureBundle` directory in your Mautic plugins folder.
2. **Enable the Plugin**:
   - Mautic plugins page, click install.
   - Or run the following command to install:
     ```bash
     php bin/console mautic:plugins:install
     ```
3. **Verify Installation**:
   - Go to Mautic's Plugin Manager and ensure "Scheduling Feature" is listed.

---

### Core Components

#### 1. Main Bundle: `SchedulingFeatureBundle.php`
**Handles**:
- Database table creation (`customleads` and `import_jobs`).
- Additional SQL operations for data schema updates.

**Key Features**:
- Creates tables on plugin install:
  - `customleads`: Stores imported data.
  - `import_jobs`: Tracks jobs for queued processing.
- Adds `segment_name` column dynamically to necessary tables.

#### 2. Controllers
**`ImportController.php`**:
Manages the upload and mapping process for data imports.

**Routes**:
- `/customimport`: Upload file and process import jobs.
- `/customimport/map`: Map CSV columns to database fields.
- `/customimport/process`: Process the import jobs.

#### 3. Commands
**`ProcessQueueCommand.php`**:
Processes queued import jobs.

- **Command**:
  ```bash
  php bin/console mautic:customimport:processqueue
  ```
- **Workflow**:
  1. Checks for queued jobs in `import_jobs`.
  2. Processes the CSV file in batches (default: 100 rows).
  3. Inserts data into `customleads`.

**`TransferDataCommand.php`**:
Transfers scheduled data from `customleads` to `leads`.

- **Command**:
  ```bash
  php bin/console mautic:customimport:transferData
  ```
- **Workflow**:
  1. Reads the schedule configuration.
  2. Moves the specified number of rows.
  3. Deletes the moved rows from `customleads`.

#### 4. Model
**`SchedulingFeatureModel.php`**:
Handles validation and formatting of CSV data.

---

### Configuration
#### Routes
Defined in `Config/config.php`:
```php
'routes' => [
    'main' => [
        'schedulingfeature_import' => [...],
        'schedulingfeature_mapping' => [...],
        'schedulingfeature_process' => [...],
    ],
],
```

#### Views
- **`index.html.php`**: Upload form for CSV files.
- **`map.html.php`**: Allows dynamic column mapping with dropdowns.

---

### Resources
- **Schedules**:
  - `schedule.txt`: Controls the number of rows moved per execution.
  - `sent_schedules.txt`: Logs processed rows.
  - `execution_counter.txt`: Tracks the number of executions.
- **Uploads**:
  - Stores uploaded CSV files.
  - Logs errors in `import_errors.log`.

---

### Commands Usage
1. **Process Import Queue**:
   ```bash
   php bin/console mautic:customimport:processqueue
   ```
2. **Transfer Scheduled Data**:
   ```bash
   php bin/console mautic:customimport:transferData
   ```

---

### Error Handling
- Errors during imports are logged in `Resources/uploads/import_errors.log`.
- Duplicate fields or invalid mapping prevents form submission.

---

### Testing and Debugging
- Debug logs are stored in `debug.log`.
- Each step of the import and transfer process has explicit error handling.

---

### File and Data Flows
1. **Upload CSV File**:
   - User uploads a file via `index.html.php` (handled by `indexAction`).
2. **Map Columns**:
   - User maps CSV headers to database fields via `map.html.php` (`mapColumnsAction`).
3. **Queue Job**:
   - Job is queued in `import_jobs` (`processImportAction`).
4. **Process Queue**:
   - `ProcessQueueCommand` processes queued jobs and inserts data into `customleads`.
5. **Transfer Data**:
   - `TransferDataCommand` moves scheduled rows from `customleads` to `leads`.

---

### Error Handling
- **Upload errors**: Displayed in UI (`indexAction`).
- **Processing errors**: Logged in `import_jobs.error_log`.
- **Transfer errors**: Rolled back via database transaction and logged in output.

---

### Detailed File, Class, and Method Explanations
#### 1. `SchedulingFeatureBundle.php`
**Class**: `SchedulingFeatureBundle`
**Namespace**: `MauticPlugin\SchedulingFeatureBundle`

**Key Methods**:
- **`onPluginInstall`**:
  - Creates necessary database tables during plugin installation.
  - Initializes schedule-related files in `Resources/schedules/`.
- **`onPluginUninstall`**:
  - Cleans up the database by dropping the `scheduling_feature` table.

#### 2. `Controller/ImportController.php`
**Class**: `ImportController`
**Namespace**: `MauticPlugin\SchedulingFeatureBundle\Controller`

**Key Methods**:
1. **`indexAction`**:
   - Displays the file upload form and processes file uploads.
2. **`mapColumnsAction`**:
   - Provides a mapping interface for CSV headers to database fields.
3. **`processImportAction`**:
   - Creates a job entry in the `import_jobs` table to queue the file for processing.

#### 3. `Command/ProcessQueueCommand.php`
**Class**: `ProcessQueueCommand`
**Namespace**: `MauticPlugin\SchedulingFeatureBundle\Command`

**Key Methods**:
1. **`execute`**:
   - Processes queued jobs sequentially.

#### 4. `Command/TransferDataCommand.php`
**Class**: `TransferDataCommand`
**Namespace**: `MauticPlugin\SchedulingFeatureBundle\Command`

**Key Methods**:
1. **`execute`**:
   - Transfers rows based on schedule configuration.

#### 5. `Model/SchedulingFeatureModel.php`
**Class**: `SchedulingFeatureModel`
**Namespace**: `MauticPlugin\SchedulingFeatureBundle\Model`

**Key Methods**:
- **`toArray`**: Serializes the object into an associative array for database insertion.
