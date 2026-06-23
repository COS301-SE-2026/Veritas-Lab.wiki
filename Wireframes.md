# Wireframes

## Login Page
<img alt="Login_Page" src="https://github.com/user-attachments/assets/66dfb862-f6b6-40ba-b8d6-9ad45d7b74ca" />

### Component Placement
The Veritas Lab logo is positioned at the top left of the page, with the text "Veritas Lab"
displayed to its right, forming the application's header identity. The page is split into two halves;
the left half contains a card component that houses the login form, while the right half displays a
decorative or illustrative background visual. Within the login card, the form is vertically stacked:
the heading "Welcome Back" or equivalent sits at the top, followed by the email label and input
field, then the password label and input field. Below the input fields, the "Remember Me"
checkbox sits on the left and the "Forgot Password" hyperlink sits on the right, aligned on the
same row. At the bottom of the card are two stacked buttons, the primary "Login" button and the
secondary "Sign Up" button.

### User Interaction Points
+ Email input field
+ Password input field
+ Remember Me checkbox
+ Forgot Password hyperlink
+ Login button (primary action)
+ Sign Up button (secondary action, redirects to Registration

### Annotations
+ The Login button is disabled until both the email and password fields contain input.
+ The email field validates for correct email format (must contain a valid domain); an inline error appears below the field on invalid format.
+ The password field masks all characters by default.
+ Failed login attempts display a non-specific error message such as "Invalid email or password" to avoid revealing which field is incorrect; this is a deliberate security measure.
+ The "Remember Me" checkbox, when checked, persists until the session across browsers restarts using a long-lived token.
+ The "Forgot Password" link navigates to a password reset flow.
+ The "Sign Up" button redirects to the Registration page without triggering any login validation.

## Register Page
<img alt="Register_Page" src="https://github.com/user-attachments/assets/b7a1d683-5749-433f-bd21-3f15d152abe4" />

### Component Placement
The Veritas Lab logo and wordmark appear in the top left, mirroring the Login page for visual
consistency. The page follows the same two-column layout, with a registration card occupying
the left half. Inside the card, the form fields are stacked vertically in the following order from top
to bottom: Full Name, Email, Password, and Confirm Password each with a label directly above
its input field. Below the input fields is the Terms of Service checkbox with accompanying label
text. At the bottom of the card is the "Create Account" button spanning the full width of the form.
An "Already have an account? Log in" link appears below the button.

### User Interaction Points
+ Full Name input field
+ Email input field
+ Password input field
+ Confirm Password input field
+ Terms of Service checkbox
+ Create Account button (primary action)
+ Log In redirect link (secondary action)

### Annotations
+ The "Create Account" button remains disabled until all fields are filled and the Terms of Service checkbox is checked.
+ The Confirm Password field validates in real time against the Password field; a mismatch displays an inline error such as "Passwords do not match" before submission is attempted.
+ The Password field enforces a minimum strength requirement (e.g., at least 8 characters, one uppercase, one number); a hint or strength indicator is shown below the field.
+ The Terms of Service checkbox is unchecked by default and must be explicitly checked to enable form submission.
+ On successful registration, the user is redirected to the Login page with a success toast notification: "Account created successfully. Please log in."
+ If the entered email is already associated with an existing account, an inline error is shown: "An account with this email already exists."
+ All fields show inline validation errors on blur (when the user leaves a field), not just on form submission, to provide early feedback.



