# Module 6: Forms & Validation

[ê Previous: Advanced Hooks](./05-advanced-hooks.md) | [Back to README](./README.md) | [Next: Data Fetching í](./07-data-fetching.md)

## Overview
Master controlled components (React's `ngModel` equivalent), React Hook Form library, validation patterns with Zod, and form submission handling.

---

## 1. Controlled Components

React forms use controlled components where form state is managed by React (unlike Angular's two-way binding).

### Basic Controlled Input

```typescript
export function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault(); // Prevent page reload
    console.log({ email, password });
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email} // Controlled by React state
        onChange={(e) => setEmail(e.target.value)} // Update state on change
      />
      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
      />
      <button type="submit">Login</button>
    </form>
  );
}
```

**Angular Comparison:**

```typescript
// Angular: Two-way binding
<input [(ngModel)]="email" type="email" />

// React: Controlled component (one-way + event)
<input
  value={email}
  onChange={(e) => setEmail(e.target.value)}
/>
```

### Multiple Inputs with Single Handler

```typescript
interface FormData {
  firstName: string;
  lastName: string;
  email: string;
  age: number;
}

export function RegistrationForm() {
  const [formData, setFormData] = useState<FormData>({
    firstName: '',
    lastName: '',
    email: '',
    age: 0,
  });

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const { name, value, type } = e.target;
    setFormData((prev) => ({
      ...prev,
      [name]: type === 'number' ? Number(value) : value,
    }));
  };

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    console.log(formData);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="firstName"
        value={formData.firstName}
        onChange={handleChange}
      />
      <input
        name="lastName"
        value={formData.lastName}
        onChange={handleChange}
      />
      <input
        name="email"
        type="email"
        value={formData.email}
        onChange={handleChange}
      />
      <input
        name="age"
        type="number"
        value={formData.age}
        onChange={handleChange}
      />
      <button type="submit">Submit</button>
    </form>
  );
}
```

### Different Input Types

```typescript
export function SurveyForm() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    category: 'general',
    subscribe: false,
    rating: 5,
    comments: '',
  });

  const handleInputChange = (
    e: React.ChangeEvent<
      HTMLInputElement | HTMLSelectElement | HTMLTextAreaElement
    >
  ) => {
    const { name, value, type } = e.target;

    // Handle checkboxes differently
    if (type === 'checkbox') {
      const checked = (e.target as HTMLInputElement).checked;
      setFormData((prev) => ({ ...prev, [name]: checked }));
    } else {
      setFormData((prev) => ({ ...prev, [name]: value }));
    }
  };

  return (
    <form>
      {/* Text input */}
      <input
        name="name"
        value={formData.name}
        onChange={handleInputChange}
      />

      {/* Email input */}
      <input
        name="email"
        type="email"
        value={formData.email}
        onChange={handleInputChange}
      />

      {/* Select dropdown */}
      <select
        name="category"
        value={formData.category}
        onChange={handleInputChange}
      >
        <option value="general">General</option>
        <option value="technical">Technical</option>
        <option value="billing">Billing</option>
      </select>

      {/* Checkbox */}
      <label>
        <input
          name="subscribe"
          type="checkbox"
          checked={formData.subscribe}
          onChange={handleInputChange}
        />
        Subscribe to newsletter
      </label>

      {/* Radio buttons */}
      <div>
        {[1, 2, 3, 4, 5].map((value) => (
          <label key={value}>
            <input
              name="rating"
              type="radio"
              value={value}
              checked={formData.rating === value}
              onChange={(e) =>
                setFormData((prev) => ({
                  ...prev,
                  rating: Number(e.target.value),
                }))
              }
            />
            {value}
          </label>
        ))}
      </div>

      {/* Textarea */}
      <textarea
        name="comments"
        value={formData.comments}
        onChange={handleInputChange}
      />

      <button type="submit">Submit</button>
    </form>
  );
}
```

---

## 2. Form Validation (Manual)

Implement validation manually before introducing libraries.

### Basic Validation

```typescript
interface Errors {
  email?: string;
  password?: string;
}

export function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [errors, setErrors] = useState<Errors>({});
  const [isSubmitting, setIsSubmitting] = useState(false);

  const validate = (): boolean => {
    const newErrors: Errors = {};

    // Email validation
    if (!email) {
      newErrors.email = 'Email is required';
    } else if (!/\S+@\S+\.\S+/.test(email)) {
      newErrors.email = 'Email is invalid';
    }

    // Password validation
    if (!password) {
      newErrors.password = 'Password is required';
    } else if (password.length < 8) {
      newErrors.password = 'Password must be at least 8 characters';
    }

    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();

    if (!validate()) return;

    setIsSubmitting(true);
    try {
      await loginAPI(email, password);
      alert('Login successful');
    } catch (error) {
      setErrors({ email: 'Invalid credentials' });
    } finally {
      setIsSubmitting(false);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <input
          type="email"
          value={email}
          onChange={(e) => {
            setEmail(e.target.value);
            // Clear error on change
            if (errors.email) {
              setErrors((prev) => ({ ...prev, email: undefined }));
            }
          }}
          aria-invalid={!!errors.email}
          aria-describedby={errors.email ? 'email-error' : undefined}
        />
        {errors.email && (
          <span id="email-error" role="alert">
            {errors.email}
          </span>
        )}
      </div>

      <div>
        <input
          type="password"
          value={password}
          onChange={(e) => {
            setPassword(e.target.value);
            if (errors.password) {
              setErrors((prev) => ({ ...prev, password: undefined }));
            }
          }}
          aria-invalid={!!errors.password}
          aria-describedby={errors.password ? 'password-error' : undefined}
        />
        {errors.password && (
          <span id="password-error" role="alert">
            {errors.password}
          </span>
        )}
      </div>

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Logging in...' : 'Login'}
      </button>
    </form>
  );
}
```

---

## 3. React Hook Form

React Hook Form provides performant, flexible form validation with minimal re-renders.

### Installation

```bash
npm install react-hook-form zod @hookform/resolvers
```

### Basic Usage

```typescript
import { useForm } from 'react-hook-form';

interface LoginFormData {
  email: string;
  password: string;
}

export function LoginForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<LoginFormData>();

  const onSubmit = async (data: LoginFormData) => {
    console.log(data);
    await loginAPI(data.email, data.password);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <div>
        <input
          {...register('email', {
            required: 'Email is required',
            pattern: {
              value: /\S+@\S+\.\S+/,
              message: 'Email is invalid',
            },
          })}
          type="email"
        />
        {errors.email && <span>{errors.email.message}</span>}
      </div>

      <div>
        <input
          {...register('password', {
            required: 'Password is required',
            minLength: {
              value: 8,
              message: 'Password must be at least 8 characters',
            },
          })}
          type="password"
        />
        {errors.password && <span>{errors.password.message}</span>}
      </div>

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Logging in...' : 'Login'}
      </button>
    </form>
  );
}
```

### With Zod Schema Validation

```typescript
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

// Define validation schema
const registrationSchema = z
  .object({
    firstName: z.string().min(1, 'First name is required'),
    lastName: z.string().min(1, 'Last name is required'),
    email: z.string().email('Invalid email address'),
    password: z
      .string()
      .min(8, 'Password must be at least 8 characters')
      .regex(/[A-Z]/, 'Must contain uppercase letter')
      .regex(/[0-9]/, 'Must contain number'),
    confirmPassword: z.string(),
    age: z.number().min(18, 'Must be 18 or older'),
    terms: z.boolean().refine((val) => val === true, {
      message: 'You must accept terms',
    }),
  })
  .refine((data) => data.password === data.confirmPassword, {
    message: "Passwords don't match",
    path: ['confirmPassword'], // Show error on confirmPassword field
  });

type RegistrationFormData = z.infer<typeof registrationSchema>;

export function RegistrationForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
    reset,
  } = useForm<RegistrationFormData>({
    resolver: zodResolver(registrationSchema),
    defaultValues: {
      firstName: '',
      lastName: '',
      email: '',
      password: '',
      confirmPassword: '',
      age: 18,
      terms: false,
    },
  });

  const onSubmit = async (data: RegistrationFormData) => {
    try {
      await registerAPI(data);
      alert('Registration successful!');
      reset(); // Clear form
    } catch (error) {
      console.error(error);
    }
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <div>
        <input {...register('firstName')} placeholder="First Name" />
        {errors.firstName && <span>{errors.firstName.message}</span>}
      </div>

      <div>
        <input {...register('lastName')} placeholder="Last Name" />
        {errors.lastName && <span>{errors.lastName.message}</span>}
      </div>

      <div>
        <input {...register('email')} type="email" placeholder="Email" />
        {errors.email && <span>{errors.email.message}</span>}
      </div>

      <div>
        <input {...register('password')} type="password" placeholder="Password" />
        {errors.password && <span>{errors.password.message}</span>}
      </div>

      <div>
        <input
          {...register('confirmPassword')}
          type="password"
          placeholder="Confirm Password"
        />
        {errors.confirmPassword && <span>{errors.confirmPassword.message}</span>}
      </div>

      <div>
        <input
          {...register('age', { valueAsNumber: true })}
          type="number"
          placeholder="Age"
        />
        {errors.age && <span>{errors.age.message}</span>}
      </div>

      <div>
        <label>
          <input {...register('terms')} type="checkbox" />
          I accept the terms and conditions
        </label>
        {errors.terms && <span>{errors.terms.message}</span>}
      </div>

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Submitting...' : 'Register'}
      </button>
    </form>
  );
}
```

### Advanced Features

#### Watch Field Values

```typescript
export function DynamicForm() {
  const { register, watch } = useForm();

  // Watch specific field
  const category = watch('category');

  // Watch all fields
  const allValues = watch();

  return (
    <form>
      <select {...register('category')}>
        <option value="individual">Individual</option>
        <option value="business">Business</option>
      </select>

      {/* Conditionally show field based on category */}
      {category === 'business' && (
        <input {...register('companyName')} placeholder="Company Name" />
      )}

      <pre>{JSON.stringify(allValues, null, 2)}</pre>
    </form>
  );
}
```

#### Set Values Programmatically

```typescript
export function ProfileForm() {
  const { register, handleSubmit, setValue, reset } = useForm<ProfileData>();

  useEffect(() => {
    // Load user data and populate form
    fetchUserProfile().then((data) => {
      setValue('name', data.name);
      setValue('email', data.email);
      // OR reset with all values
      reset(data);
    });
  }, [setValue, reset]);

  return <form>{/* ... */}</form>;
}
```

#### Field Arrays (Dynamic Lists)

```typescript
import { useForm, useFieldArray } from 'react-hook-form';

interface FormData {
  skills: Array<{ name: string; level: number }>;
}

export function SkillsForm() {
  const { register, control, handleSubmit } = useForm<FormData>({
    defaultValues: {
      skills: [{ name: '', level: 1 }],
    },
  });

  const { fields, append, remove } = useFieldArray({
    control,
    name: 'skills',
  });

  return (
    <form onSubmit={handleSubmit((data) => console.log(data))}>
      {fields.map((field, index) => (
        <div key={field.id}>
          <input
            {...register(`skills.${index}.name` as const)}
            placeholder="Skill name"
          />
          <input
            {...register(`skills.${index}.level` as const, {
              valueAsNumber: true,
            })}
            type="number"
            min="1"
            max="5"
          />
          <button type="button" onClick={() => remove(index)}>
            Remove
          </button>
        </div>
      ))}

      <button
        type="button"
        onClick={() => append({ name: '', level: 1 })}
      >
        Add Skill
      </button>

      <button type="submit">Submit</button>
    </form>
  );
}
```

#### Custom Validation

```typescript
const schema = z.object({
  username: z
    .string()
    .min(3)
    .refine(
      async (username) => {
        // Custom async validation
        const isAvailable = await checkUsernameAvailability(username);
        return isAvailable;
      },
      { message: 'Username is already taken' }
    ),
});
```

---

## 4. Reusable Form Components

### Controlled Input Component

```typescript
interface InputProps {
  label: string;
  error?: string;
  register: any; // from React Hook Form
}

export function Input({ label, error, register, ...props }: InputProps) {
  return (
    <div className="form-field">
      <label>{label}</label>
      <input
        {...register}
        {...props}
        aria-invalid={!!error}
        aria-describedby={error ? `${props.name}-error` : undefined}
      />
      {error && (
        <span id={`${props.name}-error`} role="alert" className="error">
          {error}
        </span>
      )}
    </div>
  );
}

// Usage
export function MyForm() {
  const { register, formState: { errors } } = useForm();

  return (
    <form>
      <Input
        label="Email"
        error={errors.email?.message}
        register={register('email', { required: 'Required' })}
        type="email"
        name="email"
      />
    </form>
  );
}
```

---

## 5. File Uploads

### Basic File Upload

```typescript
export function FileUploadForm() {
  const [file, setFile] = useState<File | null>(null);
  const [preview, setPreview] = useState<string>('');

  const handleFileChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const selectedFile = e.target.files?.[0];
    if (selectedFile) {
      setFile(selectedFile);

      // Create preview for images
      if (selectedFile.type.startsWith('image/')) {
        const reader = new FileReader();
        reader.onloadend = () => {
          setPreview(reader.result as string);
        };
        reader.readAsDataURL(selectedFile);
      }
    }
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!file) return;

    const formData = new FormData();
    formData.append('file', file);

    try {
      await fetch('/api/upload', {
        method: 'POST',
        body: formData,
      });
      alert('Upload successful');
    } catch (error) {
      console.error('Upload failed:', error);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="file"
        accept="image/*"
        onChange={handleFileChange}
      />
      {preview && <img src={preview} alt="Preview" style={{ width: 200 }} />}
      <button type="submit" disabled={!file}>
        Upload
      </button>
    </form>
  );
}
```

### With React Hook Form

```typescript
export function FileUploadForm() {
  const { register, handleSubmit, watch } = useForm<{ file: FileList }>();

  const fileList = watch('file');
  const file = fileList?.[0];

  const onSubmit = async (data: { file: FileList }) => {
    const formData = new FormData();
    formData.append('file', data.file[0]);
    await uploadAPI(formData);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('file')} type="file" accept="image/*" />
      {file && <p>Selected: {file.name}</p>}
      <button type="submit">Upload</button>
    </form>
  );
}
```

---

## 6. Angular Comparison

| Feature | Angular | React (Hook Form) |
|---------|---------|------------------|
| **Two-way binding** | `[(ngModel)]="value"` | `value` + `onChange` |
| **Form control** | `FormControl` | `register('field')` |
| **Form group** | `FormGroup` | `useForm()` |
| **Validation** | Validators | Zod schema |
| **Errors** | `control.errors` | `errors.field?.message` |
| **Submit** | `(ngSubmit)="onSubmit()"` | `onSubmit={handleSubmit(fn)}` |
| **Reset** | `form.reset()` | `reset()` |
| **Set value** | `control.setValue()` | `setValue('field', value)` |

---

## Summary

**Controlled Components:**
- Form state managed by React (not DOM)
- Use `value` + `onChange` pattern
- Single source of truth

**React Hook Form Benefits:**
- Less code, better performance
- Built-in validation
- TypeScript support
- Easy integration with Zod

**Best Practices:**
- Use React Hook Form for complex forms
- Validate with Zod schemas
- Clear errors on user input
- Disable submit during submission
- Provide accessible error messages

**Next:** Learn [Data Fetching í](./07-data-fetching.md)

---

[ê Previous: Advanced Hooks](./05-advanced-hooks.md) | [Back to README](./README.md) | [Next: Data Fetching í](./07-data-fetching.md)
