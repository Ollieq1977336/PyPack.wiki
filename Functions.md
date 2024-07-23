# Functions

Welcome to the OlPack functions guide! Here, you’ll find detailed information on the various functions available in OlPack, a collection of tools designed to simplify your Python experience.

## Available Functions

### `start_window(window)`

The `start_window` function initiates the Tkinter main event loop for the provided window.

- **Parameter**: `window` - The Tkinter window to use `[window].mainloop()`.
- **Example Usage**: 
  start_window(root)  # Initializes the main loop for root

### `initialize_window(title="My App", size="300x200")`

The `initialize_window` function creates and returns a Tkinter window with the specified title and size.

- **Parameters**:
  - `title` - The title of the window (e.g., `My App`).
  - `size` - The size of the window in pixels (e.g., `300x200`).
- **Example Usage**:
  window = initialize_window("My App", "300x200")

### `pack_button(window, text, command)`

The `pack_button` function adds a button to the specified Tkinter window with the given text and command.

- **Parameters**:
  - `window` - The Tkinter window where the button will be added (e.g., `root`).
  - `text` - The label text to display on the button (e.g., `"Click Me"`).
  - `command` - The function to call when the button is clicked (e.g., `button_clicked`).
- **Example Usage**:
  pack_button(window, "Click me!", on_button_clicked)

### `create_table(parent, columns)`

The `create_table` function creates a table with the specified columns in the given Tkinter widget.

- **Parameters**:
  - `parent` - The Tkinter widget (usually a `Frame` or `Window`) that will contain the table (e.g., `root`).
  - `columns` - A list of column headers (e.g., `["Name", "Age", "Occupation"]`).
- **Example Usage**:
  table = create_table(window, ["Name", "Age", "Occupation"])

### `add_row(tree, row_data)`

The `add_row` function adds a new row to an existing table (`tree`) with the given row data.

- **Parameters**:
  - `tree` - The Tkinter `Treeview` widget where rows are added (e.g., `my_table`).
  - `row_data` - A list of values for each column (e.g., `["Alice", "30", "Engineer"]`).
- **Example Usage**:
  add_row(table, ["Alice", "30", "Engineer"])

### `remove_row(tree, item_id)`

The `remove_row` function removes a row from the table identified by `item_id`.

- **Parameters**:
  - `tree` - The Tkinter `Treeview` widget from which the row will be removed (e.g., `my_table`).
  - `item_id` - The ID of the row to be removed (e.g., `row_id`).
- **Example Usage**:
  remove_row(table, row_id)

### `update_row(tree, item_id, new_data)`

The `update_row` function updates the data of a specific row identified by `item_id`.

- **Parameters**:
  - `tree` - The Tkinter `Treeview` widget containing the row (e.g., `my_table`).
  - `item_id` - The ID of the row to be updated (e.g., `row_id`).
  - `new_data` - A list of new values for the columns (e.g., `["Bob", "40", "Manager"]`).
- **Example Usage**:
  update_row(table, row_id, ["Bob", "41", "Senior Manager"])
