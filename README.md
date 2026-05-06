# Hello-git

## JavaScript Form Example

```javascript
// Create a simple form
const form = document.createElement('form');
form.id = 'myForm';

// Create input fields
const nameInput = document.createElement('input');
nameInput.type = 'text';
nameInput.placeholder = 'Enter your name';
nameInput.required = true;

const emailInput = document.createElement('input');
emailInput.type = 'email';
emailInput.placeholder = 'Enter your email';
emailInput.required = true;

// Create submit button
const submitBtn = document.createElement('button');
submitBtn.type = 'submit';
submitBtn.textContent = 'Submit';

// Append elements to form
form.appendChild(nameInput);
form.appendChild(emailInput);
form.appendChild(submitBtn);

// Append form to body
document.body.appendChild(form);

// Handle form submission
form.addEventListener('submit', (e) => {
  e.preventDefault();
  console.log('Name:', nameInput.value);
  console.log('Email:', emailInput.value);
});
```


