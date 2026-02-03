
# 1. Collection: `menus` {#1-collection-menus}

**Purpose:** Defines the platform or location (e.g., "Main Website", "Admin Sidebar").

| Field Name | Type | Interface | Options / Notes |
| --- | --- | --- | --- |
| `id` | UUID | Hidden | Primary Key |
| `status` | String | Status | Published, Draft, Archived |
| `name` | String | Input | e.g., "Global Admin Sidebar" |
| `slug` | String | Slug | **Unique.** e.g., `admin_main` (Used by Frontend) |
| `description` | Text | Textarea | Internal notes on where this menu appears |

---

# 2. Collection: `menu_items` {#2-collection-menu_items}

**Purpose:** The individual links. Supports nesting, multi-type links (Pages/Posts), and permissions.

| Field Name | Type | Interface | Options / Notes |
| --- | --- | --- | --- |
| `id` | UUID | Hidden | Primary Key |
| `status` | String | Status | Published, Draft, Archived |
| `sort` | Integer | Sort | Used for drag-and-drop ordering |
| `menu` | M2O | Relationship | **Related Collection:** `menus` |
| `parent` | M2O | Relationship | **Related Collection:** `menu_items` (Self-reference) |
| `label` | String | Input | What the user sees in the menu |
| `icon` | String | Icon | **Library:** Lucide |
| `type` | String | Dropdown | `page`, `post`, `url` |
| `url` | String | Input | Used if type is `url` |
| `page` | M2O | Relationship | **Related Collection:** `pages` (Visible if type=page) |
| `post` | M2O | Relationship | **Related Collection:** `posts` (Visible if type=post) |
| **--- PERMISSIONS ---** |  |  |  |
| `roles` | M2M | Relationship | **Related Collection:** `directus_roles` |
| `perm_collection` | String | Input | System name (e.g., `inventory`) |
| `perm_action` | String | Dropdown | `read`, `create`, `update`, `delete` |

---

## 3. The "M2A" Alternative (Optional)

If you want to be extremely "WordPress-like," instead of separate `page` and `post` fields, you can use a **Many-to-Any (M2A)** field called `link_to`. This allows a single field to point to *any* item in *any* collection.

### Configuration Checklist for "Tree View"

Once you’ve created the fields above, go to the **`menu_items`** collection view:

1. **Layout:** Select **Tree View**.
2. **Parent Field:** Set to `parent`.
3. **Sort Field:** Set to `sort`.
4. **Display Template:** Use `{{label}}`.

---

## 4. Frontend Response Mapping

When you query this from your ShadCN app, the JSON will look like this:

```json
{
  "label": "Inventory",
  "icon": "package",
  "url": "/products/inventory",
  "perm_collection": "inventory",
  "perm_action": "read",
  "children": [
    {
      "label": "Stock Levels",
      "url": "/products/inventory/stock"
    }
  ]
}

```