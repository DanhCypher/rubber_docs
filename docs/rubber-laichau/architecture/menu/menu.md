---
sidebar_position: 1
---

To manage multiple menu types (Admin, Website, Mobile) effectively in Directus, you should move from a single "list of links" to a **Two-Collection Architecture**.

This is exactly how enterprise CMS systems handle multi-channel navigation. It allows you to define a "Menu" container and then attach specific "Items" to it.

---

## 1. The Architecture

See detailed schema configuration: [Collection: `menus`](schema_collection.md#1-collection-menus)

### Collection A: `menus` (The Containers)

This collection defines the **where**.

* **Name:** (e.g., "Admin Sidebar", "Website Header", "Mobile App Bottom Bar")
* **ID/Slug:** (e.g., `admin_sidebar`, `web_main`, `app_footer`) — *This is what your frontend will query.*
* **Description:** Internal notes for the team

### Collection B: `menu_items` (The Links)

See detailed schema configuration: [Collection: `menu_items`](schema_collection.md#2-collection-menu_items)

This collection defines the **what**.

* **Menu:** M2O to `menus` (tells the item which menu it belongs to).
* **Label/Title:** What the user sees.
* **Icon:** String (essential for Mobile and Admin menus).
* **URL/Route:** The path.
* **Parent:** M2O to `menu_items` (for the WordPress-style nesting we discussed).
* **Role/Permission fields:** The logic we built previously (M2M Roles, Permission Collection, Action).

---

## 2. Managing the UI in Directus

### Grouping by Menu

Instead of looking at one giant list of 100 links, use **Grouping** in the Content view:

1. In the `menu_items` collection, click **Layout Options**.
2. Set **Group by** to the `Menu` field.
3. Now, your links are neatly categorized by "Website," "Admin," and "Mobile."

### The "Menu Item Type" Toggle

Because different menus need different data (e.g., Mobile needs an icon, Website might not), add a **Condition** to the fields:

* **Page Link:** Visible only if `Type` is "Internal".
* **Icon:** Visible only if the parent `Menu.slug` contains "admin" or "mobile".

---

## 3. Frontend Implementation (The "Targeted Fetch")

Now your code doesn't just ask for "The Menu." It asks for the specific menu it needs.

```typescript
// Example: Fetching ONLY the Mobile App Menu
const getMobileMenu = async () => {
  return await client.request(
    readItems('menu_items', {
      filter: {
        menu: { slug: { _eq: 'app_footer' } }, // Target the specific menu
        parent: { _null: true } // Start at the top of the tree
      },
      sort: ['sort'],
      fields: ['label', 'icon', 'url', 'children.*.*'] // Get nested items
    })
  );
};

```

---

## 4. Benefit Summary

| Feature | Admin Menu | Website Menu | Mobile Menu |
| --- | --- | --- | --- |
| **Permissions** | Strict (tied to Roles) | Mostly Public | User-specific |
| **Visuals** | Icons + Labels | Text only (usually) | Icons + Short Labels |
| **Nesting** | Deep (Collapsible) | Mega-menus | Flat or 1-level deep |
| **Directus Setup** | `menu_items` with `admin` tag | `menu_items` with `web` tag | `menu_items` with `app` tag |

### Why this is "Future Proof"

If you launch a new "Partner Portal" next month, you don't need to change your database. You just add a new entry to the `menus` collection called "Partner Portal," add its items, and tell your new portal app to fetch `slug == 'partner_portal'`.

**Would you like me to create the Directus "Permissions" filter for the API so that "Sellers" can only see menu items that they have permission to access?**