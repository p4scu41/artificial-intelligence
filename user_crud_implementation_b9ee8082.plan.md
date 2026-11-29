---
name: User CRUD Implementation
overview: Implement full CRUD operations for the User model with an Inertia.js + Vue 3 interface, following existing Jetstream patterns. All authenticated users can manage users, with editable fields limited to name and email.
todos:
  - id: create-controller
    content: Create UserController with index, create, store, edit, update, destroy methods
    status: completed
  - id: add-routes
    content: Add resource routes to web.php within authenticated middleware
    status: completed
  - id: create-index-page
    content: Create Users/Index.vue with table listing and pagination
    status: completed
  - id: create-create-page
    content: Create Users/Create.vue and CreateUserForm.vue component
    status: completed
  - id: create-edit-page
    content: Create Users/Edit.vue and UpdateUserForm.vue component
    status: completed
  - id: update-navigation
    content: Add Users navigation link to AppLayout.vue
    status: completed
  - id: create-index-test
    content: Create test for users index page (list users, pagination)
    status: completed
  - id: create-store-test
    content: Create test for user creation (store method)
    status: completed
  - id: create-update-test
    content: Create test for user update (name and email validation)
    status: completed
  - id: create-destroy-test
    content: Create test for user deletion
    status: completed
---

# User CRUD Implementation Plan

This plan implements CRUD operations for the User model following Laravel Jetstream patterns with Inertia.js and Vue 3.

## Architecture Overview

Following the existing Teams CRUD pattern:

- Controller handles backend logic and Inertia responses
- Vue pages use AppLayout and form components
- Routes protected by authentication middleware
- Forms use Inertia's `useForm` composable

## Implementation Steps

### 1. Create UserController

**File**: `app/Http/Controllers/UserController.php`

Create a controller with:

- `index()` - List all users with pagination
- `create()` - Show create form
- `store()` - Handle user creation (name, email, auto-generate password)
- `edit($id)` - Show edit form
- `update($id)` - Handle user updates (name, email only)
- `destroy($id)` - Handle user deletion

**Key points**:

- Use `User::query()->paginate(15)` for listing
- Password: auto-generate secure password on create (not editable in forms)
- Validation: same rules as `UpdateUserProfileInformation` for name/email
- Email uniqueness: ignore current user ID on update

### 2. Add Routes

**File**: `routes/web.php`

Add resource routes within the authenticated middleware group:

```php
Route::resource('users', UserController::class);
```

This creates:

- GET `/users` → index
- GET `/users/create` → create
- POST `/users` → store
- GET `/users/{user}` → show (optional, can reuse edit)
- GET `/users/{user}/edit` → edit
- PUT/PATCH `/users/{user}` → update
- DELETE `/users/{user}` → destroy

### 3. Create Vue Pages

#### Users Index Page

**File**: `resources/js/Pages/Users/Index.vue`

Features:

- Table listing users (name, email, created date)
- "Create User" button
- Edit/Delete action buttons per row
- Pagination using Inertia's pagination props
- Follow Dashboard.vue layout pattern

#### Users Create Page

**File**: `resources/js/Pages/Users/Create.vue`

Features:

- Uses `CreateUserForm` component
- AppLayout with "Create User" header
- Follows Teams/Create.vue pattern

#### Users Edit Page

**File**: `resources/js/Pages/Users/Edit.vue`

Features:

- Uses `UpdateUserForm` component
- Receives user as prop
- AppLayout with "Edit User" header
- Follows Profile/Show.vue pattern

### 4. Create Form Components

#### Create User Form

**File**: `resources/js/Pages/Users/Partials/CreateUserForm.vue`

Features:

- FormSection component wrapper
- TextInput for name and email
- Validation error display (InputError components)
- Uses Inertia `useForm` with POST to `/users`
- Password field hidden (auto-generated)

#### Update User Form

**File**: `resources/js/Pages/Users/Partials/UpdateUserForm.vue`

Features:

- Pre-filled form with existing user data
- TextInput for name and email
- PUT method via `_method` field
- Validation error display
- Follows UpdateProfileInformationForm.vue pattern

### 5. Update Navigation

**File**: `resources/js/Layouts/AppLayout.vue`

Add "Users" navigation link:

- Add NavLink in desktop navigation (around line 50)
- Add ResponsiveNavLink in mobile navigation (around line 194)
- Link to `route('users.index')`

### 6. Create Feature Tests

**Files**: `tests/Feature/UserManagementTest.php` or separate test files

Create comprehensive tests following existing test patterns:

#### Test: Users Index

- Test authenticated user can view users list
- Test pagination works correctly
- Test unauthenticated users are redirected

#### Test: Create User

- Test authenticated user can create new user
- Test validation (name required, email required and unique)
- Test password is auto-generated
- Test user is created with personal team

#### Test: Update User

- Test authenticated user can update user name and email
- Test email uniqueness validation (ignore current user)
- Test validation errors are displayed

#### Test: Delete User

- Test authenticated user can delete user
- Test user and related data are removed
- Consider test for preventing self-deletion (optional)

**Test patterns** (following `CreateTeamTest.php`, `UpdateTeamNameTest.php`):

- Use `RefreshDatabase` trait
- Use `actingAs()` for authentication
- Assert database state changes
- Test validation rules

## Code Patterns Reference

**Controller validation** (similar to `UpdateUserProfileInformation.php`):

```php
Validator::make($input, [
    'name' => ['required', 'string', 'max:255'],
    'email' => ['required', 'email', 'max:255', Rule::unique('users')->ignore($user->id)],
])->validateWithBag('updateUser');
```

**Inertia form submission** (similar to `UpdateProfileInformationForm.vue`):

```javascript
const form = useForm({
    _method: 'PUT',
    name: props.user.name,
    email: props.user.email,
});

form.post(route('users.update', props.user.id), {
    preserveScroll: true,
});
```

**Index pagination** (Inertia automatically handles):

```php
return Inertia::render('Users/Index', [
    'users' => User::query()->latest()->paginate(15),
]);
```

**Test example** (following CreateTeamTest.php pattern):

```php
public function test_users_can_be_created(): void
{
    $this->actingAs(User::factory()->create());

    $this->post('/users', [
        'name' => 'Test User',
        'email' => 'test@example.com',
    ]);

    $this->assertDatabaseHas('users', [
        'name' => 'Test User',
        'email' => 'test@example.com',
    ]);
}
```

## File Structure

```
app/Http/Controllers/
  └── UserController.php (new)

routes/
  └── web.php (modify - add routes)

resources/js/Pages/Users/
  ├── Index.vue (new)
  ├── Create.vue (new)
  ├── Edit.vue (new)
  └── Partials/
      ├── CreateUserForm.vue (new)
      └── UpdateUserForm.vue (new)

resources/js/Layouts/
  └── AppLayout.vue (modify - add navigation link)

tests/Feature/
  └── UserManagementTest.php (new - or separate test files)
```

## Considerations

1. **Password**: Auto-generate secure random password on create (users can reset via forgot password)
2. **Delete protection**: Consider preventing deletion of currently authenticated user
3. **Team relationships**: Deleting user may need team cleanup (handled by Jetstream's DeleteUser action)
4. **Email verification**: New users created via CRUD start with unverified email (matches registration behavior)
