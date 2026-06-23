## Wireframes

### Login Page
<img width="1440" height="1024" alt="Login_Page" src="https://github.com/user-attachments/assets/66dfb862-f6b6-40ba-b8d6-9ad45d7b74ca" />

#### Component Placement
The Veritas Lab logo is positioned at the top left of the page, with the text "Veritas Lab"
displayed to its right, forming the application's header identity. The page is split into two halves;
the left half contains a card component that houses the login form, while the right half displays a
decorative or illustrative background visual. Within the login card, the form is vertically stacked:
the heading "Welcome Back" or equivalent sits at the top, followed by the email label and input
field, then the password label and input field. Below the input fields, the "Remember Me"
checkbox sits on the left and the "Forgot Password" hyperlink sits on the right, aligned on the
same row. At the bottom of the card are two stacked buttons, the primary "Login" button and the
secondary "Sign Up" button.

#### User Interaction Points
+ Email input field
+ Password input field
+ Remember Me checkbox
+ Forgot Password hyperlink
+ Login button (primary action)
+ Sign Up button (secondary action, redirects to Registration

#### Annotations
+ The Login button is disabled until both the email and password fields contain input.
+ The email field validates for correct email format (must contain a valid domain); an inline error appears below the field on invalid format.
+ The password field masks all characters by default.
+ Failed login attempts display a non-specific error message such as "Invalid email or password" to avoid revealing which field is incorrect; this is a deliberate security measure.
+ The "Remember Me" checkbox, when checked, persists until the session across browsers restarts using a long-lived token.
+ The "Forgot Password" link navigates to a password reset flow.
+ The "Sign Up" button redirects to the Registration page without triggering any login validation.







