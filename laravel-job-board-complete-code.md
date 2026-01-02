# Laravel Job Board - Complete Code Implementation

**Project:** intro-to-php-RENDIFAUZI10223069
**Structure:** www/app/ (Laravel root)

---

## Table of Contents

1. [Controllers](#controllers)
2. [Policies](#policies)
3. [Requests & Middleware](#requests--middleware)
4. [Components (Classes)](#components-classes)
5. [Components (Views)](#components-views)
6. [Views](#views)
7. [Configuration Files](#configuration-files)

---

# Controllers

## 1. JobController.php

**Location:** `www/app/app/Http/Controllers/JobController.php`

```php
<?php

namespace App\Http\Controllers;

use App\Models\Job;

class JobController extends Controller
{
    /**
     * Display a listing of jobs.
     */
    public function index()
    {
        $this->authorize('viewAny', Job::class);
        
        $filters = request()->only([
            'search', 
            'min_salary', 
            'max_salary', 
            'experience', 
            'category'
        ]);

        return view('job.index', [
            'jobs' => Job::with('employer')
                ->latest()
                ->filter($filters)
                ->get()
        ]);
    }

    /**
     * Display the specified job.
     */
    public function show(Job $job)
    {
        $this->authorize('view', $job);
        
        return view('job.show', [
            'job' => $job->load('employer', 'employer.jobs')
        ]);
    }
}
```

---

## 2. AuthController.php

**Location:** `www/app/app/Http/Controllers/AuthController.php`

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;

class AuthController extends Controller
{
    /**
     * Show the login form.
     */
    public function create()
    {
        return view('auth.create');
    }

    /**
     * Handle login request.
     */
    public function store(Request $request)
    {
        $request->validate([
            'email' => 'required|email',
            'password' => 'required'
        ]);

        $credentials = $request->only('email', 'password');
        $remember = $request->filled('remember');

        if (Auth::attempt($credentials, $remember)) {
            $request->session()->regenerate();
            return redirect()->intended('/');
        }

        return back()->with('error', 'Invalid credentials');
    }

    /**
     * Handle logout request.
     */
    public function destroy()
    {
        Auth::logout();
        
        request()->session()->invalidate();
        request()->session()->regenerateToken();

        return redirect('/');
    }
}
```

---

## 3. JobApplicationController.php

**Location:** `www/app/app/Http/Controllers/JobApplicationController.php`

```php
<?php

namespace App\Http\Controllers;

use App\Models\Job;
use Illuminate\Http\Request;

class JobApplicationController extends Controller
{
    /**
     * Show the application form.
     */
    public function create(Job $job)
    {
        $this->authorize('apply', $job);
        
        return view('job_application.create', ['job' => $job]);
    }

    /**
     * Store a new job application.
     */
    public function store(Job $job, Request $request)
    {
        $this->authorize('apply', $job);

        $validatedData = $request->validate([
            'expected_salary' => 'required|numeric|min:1|max:1000000000',
            'cv' => 'required|file|mimes:pdf|max:2048',
        ]);

        $file = $request->file('cv');
        $path = $file->store('cvs', 'private');

        $job->jobApplications()->create([
            'user_id' => $request->user()->id,
            'expected_salary' => $validatedData['expected_salary'],
            'cv_path' => $path,
        ]);

        return redirect()
            ->route('jobs.show', $job)
            ->with('success', 'Job application submitted successfully!');
    }
}
```

---

## 4. MyApplicationController.php

**Location:** `www/app/app/Http/Controllers/MyApplicationController.php`

```php
<?php

namespace App\Http\Controllers;

use App\Models\JobApplication;

class MyApplicationController extends Controller
{
    /**
     * Display user's applications.
     */
    public function index()
    {
        return view('my_applications.index', [
            'applications' => auth()->user()
                ->jobApplications()
                ->with([
                    'job' => function($query) {
                        return $query
                            ->withCount('jobApplications')
                            ->withAvg('jobApplications', 'expected_salary')
                            ->withTrashed();
                    },
                    'job.employer'
                ])
                ->latest()
                ->get(),
        ]);
    }

    /**
     * Cancel an application.
     */
    public function destroy(JobApplication $myApplication)
    {
        $myApplication->delete();

        return redirect()
            ->back()
            ->with('success', 'Application removed successfully.');
    }
}
```

---

## 5. EmployerController.php

**Location:** `www/app/app/Http/Controllers/EmployerController.php`

```php
<?php

namespace App\Http\Controllers;

use App\Models\Employer;
use Illuminate\Http\Request;

class EmployerController extends Controller
{
    /**
     * Show the employer registration form.
     */
    public function create()
    {
        $this->authorize('create', Employer::class);
        
        return view('employer.create');
    }

    /**
     * Register as employer.
     */
    public function store(Request $request)
    {
        $this->authorize('create', Employer::class);
        
        auth()->user()->employer()->create(
            $request->validate([
                'company_name' => 'required|min:3|unique:employers,company_name',
            ])
        );

        return redirect()
            ->route('jobs.index')
            ->with('success', 'Employer profile created successfully.');
    }
}
```

---

## 6. MyJobController.php

**Location:** `www/app/app/Http/Controllers/MyJobController.php`

```php
<?php

namespace App\Http\Controllers;

use App\Http\Requests\JobRequest;
use App\Models\Job;

class MyJobController extends Controller
{
    /**
     * Display employer's jobs.
     */
    public function index()
    {
        $this->authorize('viewAnyEmployer', Job::class);

        return view('my_job.index', [
            'jobs' => auth()->user()->employer
                ->jobs()
                ->with('employer', 'jobApplications', 'jobApplications.user')
                ->withTrashed()
                ->latest()
                ->get()
        ]);
    }

    /**
     * Show the job creation form.
     */
    public function create()
    {
        $this->authorize('create', Job::class);
        
        return view('my_job.create');
    }

    /**
     * Store a new job.
     */
    public function store(JobRequest $request)
    {
        $this->authorize('create', Job::class);
        
        auth()->user()->employer->jobs()->create($request->validated());

        return redirect()
            ->route('my-jobs.index')
            ->with('success', 'Job created successfully!');
    }

    /**
     * Show the job edit form.
     */
    public function edit(Job $myJob)
    {
        $this->authorize('update', $myJob);
        
        return view('my_job.edit', ['job' => $myJob]);
    }

    /**
     * Update the job.
     */
    public function update(JobRequest $request, Job $myJob)
    {
        $this->authorize('update', $myJob);
        
        $myJob->update($request->validated());

        return redirect()
            ->route('my-jobs.index')
            ->with('success', 'Job updated successfully!');
    }

    /**
     * Delete the job.
     */
    public function destroy(Job $myJob)
    {
        $this->authorize('delete', $myJob);
        
        $myJob->delete();

        return redirect()
            ->route('my-jobs.index')
            ->with('success', 'Job deleted successfully!');
    }
}
```

---

# Policies

## 1. JobPolicy.php

**Location:** `www/app/app/Policies/JobPolicy.php`

```php
<?php

namespace App\Policies;

use App\Models\Job;
use App\Models\User;
use Illuminate\Auth\Access\Response;

class JobPolicy
{
    /**
     * Determine whether the user can view any jobs.
     */
    public function viewAny(?User $user): bool
    {
        return true;
    }

    /**
     * Determine whether employer can view any jobs.
     */
    public function viewAnyEmployer(User $user): bool
    {
        return true;
    }

    /**
     * Determine whether the user can view the job.
     */
    public function view(?User $user, Job $job): bool
    {
        return true;
    }

    /**
     * Determine whether the user can create jobs.
     */
    public function create(User $user): bool
    {
        return null !== $user->employer;
    }

    /**
     * Determine whether the user can update the job.
     */
    public function update(User $user, Job $job): bool | Response
    {
        if ($job->employer->user_id !== $user->id) {
            return false;
        }

        if ($job->jobApplications()->count() > 0) {
            return Response::deny('You cannot update a job that has applications.');
        }

        return true;
    }

    /**
     * Determine whether the user can delete the job.
     */
    public function delete(User $user, Job $job): bool
    {
        return $job->employer->user_id === $user->id;
    }

    /**
     * Determine whether the user can apply to the job.
     */
    public function apply(User $user, Job $job): bool
    {
        return !$job->hasUserApplied($user);
    }
}
```

---

## 2. EmployerPolicy.php

**Location:** `www/app/app/Policies/EmployerPolicy.php`

```php
<?php

namespace App\Policies;

use App\Models\Employer;
use App\Models\User;

class EmployerPolicy
{
    /**
     * Determine whether the user can create an employer profile.
     */
    public function create(User $user): bool
    {
        return null === $user->employer;
    }

    /**
     * Determine whether the user can update the employer.
     */
    public function update(User $user, Employer $employer): bool
    {
        return $employer->user_id === $user->id;
    }
}
```

---

# Requests & Middleware

## 1. JobRequest.php

**Location:** `www/app/app/Http/Requests/JobRequest.php`

```php
<?php

namespace App\Http\Requests;

use App\Models\Job;
use Illuminate\Foundation\Http\FormRequest;

class JobRequest extends FormRequest
{
    /**
     * Determine if the user is authorized to make this request.
     */
    public function authorize(): bool
    {
        return true;
    }

    /**
     * Get the validation rules that apply to the request.
     */
    public function rules(): array
    {
        return [
            'title' => 'required|string|max:255',
            'location' => 'required|string|max:255',
            'salary' => 'required|numeric|min:5000',
            'description' => 'required|string',
            'experience' => 'required|in:' . implode(',', Job::$experience),
            'category' => 'required|in:' . implode(',', Job::$category),
        ];
    }
}
```

---

## 2. EmployerMiddleware.php

**Location:** `www/app/app/Http/Middleware/EmployerMiddleware.php`

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class EmployerMiddleware
{
    /**
     * Handle an incoming request.
     */
    public function handle(Request $request, Closure $next): Response
    {
        if (null === $request->user() || null === $request->user()->employer) {
            return redirect()
                ->route('employer.create')
                ->with('error', 'You need to register as an employer first!');
        }

        return $next($request);
    }
}
```

---

# Components (Classes)

## 1. TextInput.php

**Location:** `www/app/app/View/Components/TextInput.php`

```php
<?php

namespace App\View\Components;

use Illuminate\View\Component;
use Illuminate\View\View;

class TextInput extends Component
{
    /**
     * Create a new component instance.
     */
    public function __construct(
        public ?string $value = null,
        public ?string $name = null,
        public ?string $placeholder = null,
        public ?string $formRef = null,
        public ?string $type = 'text'
    ) {}

    /**
     * Get the view / contents that represent the component.
     */
    public function render(): View
    {
        return view('components.text-input');
    }
}
```

---

## 2. Label.php

**Location:** `www/app/app/View/Components/Label.php`

```php
<?php

namespace App\View\Components;

use Illuminate\View\Component;
use Illuminate\View\View;

class Label extends Component
{
    /**
     * Create a new component instance.
     */
    public function __construct(
        public ?string $for = '',
        public ?bool $required = false,
    ) {}

    /**
     * Get the view / contents that represent the component.
     */
    public function render(): View
    {
        return view('components.label');
    }
}
```

---

## 3. RadioGroup.php

**Location:** `www/app/app/View/Components/RadioGroup.php`

```php
<?php

namespace App\View\Components;

use Illuminate\View\Component;
use Illuminate\View\View;

class RadioGroup extends Component
{
    /**
     * Create a new component instance.
     */
    public function __construct(
        public string $name,
        public array $options,
        public ?bool $allOption = true,
        public ?string $value = null,
    ) {}

    /**
     * Get the view / contents that represent the component.
     */
    public function render(): View
    {
        return view('components.radio-group');
    }

    /**
     * Get options with labels.
     */
    public function optionsWithLabels(): array
    {
        return array_is_list($this->options)
            ? array_combine($this->options, $this->options)
            : $this->options;
    }
}
```

---

## 4. Breadcrumbs.php

**Location:** `www/app/app/View/Components/Breadcrumbs.php`

```php
<?php

namespace App\View\Components;

use Illuminate\View\Component;
use Illuminate\View\View;

class Breadcrumbs extends Component
{
    /**
     * Create a new component instance.
     */
    public function __construct(
        public array $links
    ) {}

    /**
     * Get the view / contents that represent the component.
     */
    public function render(): View
    {
        return view('components.breadcrumbs');
    }
}
```

---

# Components (Views)

## 1. layout.blade.php

**Location:** `www/app/resources/views/components/layout.blade.php`

```php
<!DOCTYPE html>
<html lang="{{ str_replace('_', '-', app()->getLocale()) }}">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Laravel Job Board</title>
    @vite(['resources/css/app.css', 'resources/js/app.js'])
</head>
<body class="mx-auto mt-10 max-w-2xl bg-gradient-to-r from-indigo-100 via-purple-50 to-pink-100 text-slate-700">
    <nav class="mb-8 flex justify-between text-lg font-medium">
        <ul class="flex space-x-2">
            <li>
                <a href="{{ route('jobs.index') }}">Home</a>
            </li>
        </ul>

        <ul class="flex space-x-2">
            @auth
                <li>
                    <a href="{{ route('my-applications.index') }}">
                        {{ auth()->user()->name ?? 'Anonymous' }} : Applications
                    </a>
                </li>
                <li>
                    <a href="{{ route('my-jobs.index') }}">
                        My Jobs
                    </a>
                </li>
                <li>
                    <form action="{{ route('auth.destroy') }}" method="POST">
                        @csrf
                        @method('DELETE')
                        <button>Sign Out</button>
                    </form>
                </li>
            @else
                <li>
                    <a href="{{ route('auth.create') }}">Sign In</a>
                </li>
            @endauth
        </ul>
    </nav>

    @if(session('success'))
        <div role="alert" class="my-8 rounded-md border-l-4 border-green-300 bg-green-100 p-4 text-green-700 opacity-75">
            <p class="font-bold">Success!</p>
            <p>{{ session('success') }}</p>
        </div>
    @endif

    @if(session('error'))
        <div role="alert" class="my-8 rounded-md border-l-4 border-red-300 bg-red-100 p-4 text-red-700 opacity-75">
            <p class="font-bold">Error!</p>
            <p>{{ session('error') }}</p>
        </div>
    @endif

    {{ $slot }}
</body>
</html>
```

---

## 2. card.blade.php

**Location:** `www/app/resources/views/components/card.blade.php`

```php
<article {{ $attributes->class(['rounded-md border border-slate-300 bg-white p-4 shadow-sm']) }}>
    {{ $slot }}
</article>
```

---

## 3. tag.blade.php

**Location:** `www/app/resources/views/components/tag.blade.php`

```php
<div {{ $attributes->class(['rounded-md border border-slate-300 px-2 py-1 text-xs']) }}>
    {{ $slot }}
</div>
```

---

## 4. button.blade.php

**Location:** `www/app/resources/views/components/button.blade.php`

```php
<button {{ $attributes->class(['rounded-md border border-slate-300 bg-white px-2.5 py-1.5 text-center text-sm font-semibold text-black shadow-sm hover:bg-slate-100']) }}>
    {{ $slot }}
</button>
```

---

## 5. link-button.blade.php

**Location:** `www/app/resources/views/components/link-button.blade.php`

```php
<a {{ $attributes->class(['rounded-md border border-slate-300 bg-white px-2.5 py-1.5 text-center text-sm font-semibold text-black shadow-sm hover:bg-slate-100']) }}>
    {{ $slot }}
</a>
```

---

## 6. text-input.blade.php

**Location:** `www/app/resources/views/components/text-input.blade.php`

```php
<div class="relative">
    @if('textarea' !== $type)
        @if($formRef)
            <button type="button" class="absolute top-0 right-0 flex h-full items-center pr-2" 
                    @click="$refs['input-{{ $name }}'].value = ''; $refs['{{ $formRef }}'].submit()">
                <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="h-4 w-4 text-slate-500">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18 18 6M6 6l12 12"/>
                </svg>
            </button>
        @endif
        <input x-ref="input-{{ $name }}" placeholder="{{ $placeholder }}" name="{{ $name }}" 
               value="{{ old($name, $value) }}" id="{{ $name }}" type="{{ $type }}" 
               @class([
                   'w-full rounded-md border-0 py-1.5 px-2.5 text-sm ring-1 placeholder:text-slate-400 focus:ring-2',
                   'pr-8' => $formRef,
                   'ring-slate-300' => !$errors->has($name),
                   'ring-red-300' => $errors->has($name),
               ])/>
    @else
        <textarea x-ref="input-{{ $name }}" id="{{ $name }}" name="{{ $name }}"
                  @class([
                      'w-full rounded-md border-0 py-1.5 px-2.5 text-sm ring-1 placeholder:text-slate-400 focus:ring-2',
                      'pr-8' => $formRef,
                      'ring-slate-300' => !$errors->has($name),
                      'ring-red-300' => $errors->has($name),
                  ])>{{ old($name, $value) }}</textarea>
    @endif

    @error($name)
        <div class="mt-1 text-xs text-red-500">
            {{ $message }}
        </div>
    @enderror
</div>
```

---

## 7. label.blade.php

**Location:** `www/app/resources/views/components/label.blade.php`

```php
<label class="mb-2 block text-sm font-medium text-slate-900" for="{{ $for }}">
    {{ $slot }} @if($required)<span class="text-red-500">*</span>@endif
</label>
```

---

## 8. radio-group.blade.php

**Location:** `www/app/resources/views/components/radio-group.blade.php`

```php
@if($allOption)
    <label for="{{ $name }}" class="mb-1 flex items-center">
        <input type="radio" name="{{ $name }}" value=""
               @checked(!($value ?? request($name)))/>
        <span class="ml-2">All</span>
    </label>
@endif

@foreach($optionsWithLabels() as $label => $option)
    <label for="{{ $name }}" class="mb-1 flex items-center">
        <input type="radio" name="{{ $name }}" value="{{ $option }}"
               @checked($option === ($value ?? request($name)))/>
        <span class="ml-2">{{ Str::ucfirst($label) }}</span>
    </label>
@endforeach

@error($name)
    <div class="mt-1 text-xs text-red-500">
        {{ $message }}
    </div>
@enderror
```

---

## 9. breadcrumbs.blade.php

**Location:** `www/app/resources/views/components/breadcrumbs.blade.php`

```php
<nav {{ $attributes }}>
    <ul class="flex space-x-4 text-slate-500">
        <li>
            <a href="/">Home</a>
        </li>

        @foreach($links as $label => $link)
            <li>→</li>
            <li>
                <a href="{{ $link }}">
                    {{ $label }}
                </a>
            </li>
        @endforeach
    </ul>
</nav>
```

---

## 10. job-card.blade.php

**Location:** `www/app/resources/views/components/job-card.blade.php`

```php
<x-card class="mb-4">
    <div class="mb-4 flex justify-between">
        <h2 class="text-lg font-medium">
            {{ $job->title }}
        </h2>
        <div class="text-slate-500">
            ${{ number_format($job->salary) }}
        </div>
    </div>
    
    <div class="mb-4 flex items-center justify-between text-sm text-slate-500">
        <div class="flex space-x-4 items-center">
            <div>{{ $job->employer->company_name }}</div>
            <div>{{ $job->location }}</div>
            @if($job->deleted_at)
                <span class="text-xs text-red-500">Deleted</span>
            @endif
        </div>
        <div class="flex space-x-1 text-xs">
            <x-tag>
                <a href="{{ route('jobs.index', ['experience' => $job->experience]) }}">
                    {{ Str::ucfirst($job->experience) }}
                </a>
            </x-tag>
            <x-tag>
                <a href="{{ route('jobs.index', ['category' => $job->category]) }}">
                    {{ $job->category }}
                </a>
            </x-tag>
        </div>
    </div>
    
    {{ $slot }}
</x-card>
```

---

# Views

## 1. auth/create.blade.php

**Location:** `www/app/resources/views/auth/create.blade.php`

```php
<x-layout>
    <h1 class="my-16 text-center text-4xl font-medium text-slate-600">Sign in to your account</h1>
    <x-card class="py-8 px-16">
        <form action="{{ route('auth.store') }}" method="POST">
            @csrf
            <div class="mb-8">
                <x-label for="email" :required="true">E-mail</x-label>
                <x-text-input name="email" type="email" required/>
            </div>

            <div class="mb-8">
                <x-label for="password" :required="true">Password</x-label>
                <x-text-input name="password" type="password" required/>
            </div>

            <div class="mb-8 flex justify-between text-sm font-medium">
                <div>
                    <div class="flex items-center space-x-2">
                        <input type="checkbox" name="remember" class="rounded-sm border border-slate-400"/>
                        <label for="remember">Remember me</label>
                    </div>
                </div>
                <div>
                    <a href="#" class="text-indigo-600 hover:underline">Forgot password?</a>
                </div>
            </div>

            <x-button class="w-full bg-green-50">Login</x-button>
        </form>
    </x-card>
</x-layout>
```

---

## 2. job/index.blade.php

**Location:** `www/app/resources/views/job/index.blade.php`

```php
<x-layout>
    <x-breadcrumbs class="mb-4" :links="['Jobs' => '#']"/>

    <x-card class="mb-4 text-sm" x-data="">
        <form x-ref="filters" id="filtering-form" action="{{ route('jobs.index') }}" method="GET">
            <div class="mb-4 grid grid-cols-2 gap-4">
                <div>
                    <div class="mb-1 font-semibold">Search</div>
                    <x-text-input name="search" value="{{ request('search') }}" 
                                  placeholder="Search for any text" form-ref="filters"/>
                </div>

                <div>
                    <div class="mb-1 font-semibold">Salary</div>
                    <div class="flex space-x-2">
                        <x-text-input name="min_salary" value="{{ request('min_salary') }}" 
                                      placeholder="From" form-ref="filters"/>
                        <x-text-input name="max_salary" value="{{ request('max_salary') }}" 
                                      placeholder="To" form-ref="filters"/>
                    </div>
                </div>

                <div>
                    <div class="mb-1 font-semibold">Experience</div>
                    <x-radio-group name="experience"
                                   :options="array_combine(array_map('ucfirst', \App\Models\Job::$experience), \App\Models\Job::$experience)"/>
                </div>

                <div>
                    <div class="mb-1 font-semibold">Category</div>
                    <x-radio-group name="category" :options="\App\Models\Job::$category"/>
                </div>
            </div>

            <x-button class="w-full">Filter</x-button>
        </form>
    </x-card>

    @foreach ($jobs as $job)
        <x-job-card :job="$job">
            <div>
                <x-link-button :href="route('jobs.show', $job)">
                    Show Details
                </x-link-button>
            </div>
        </x-job-card>
    @endforeach
</x-layout>
```

---

## 3. job/show.blade.php

**Location:** `www/app/resources/views/job/show.blade.php`

```php
<x-layout>
    <x-breadcrumbs class="mb-4" :links="['Jobs' => route('jobs.index'), $job->title => '#']"/>
    
    <x-job-card :job="$job">
        <p class="text-sm text-slate-500 mb-4">{!! nl2br(e($job->description)) !!}</p>

        @can('apply', $job)
            <x-link-button :href="route('jobs.applications.create', $job)">
                Apply for this job
            </x-link-button>
        @else
            <div class="text-center text-sm font-medium text-slate-500">
                You have already applied to this job.
            </div>
        @endcan
    </x-job-card>

    <x-card class="mb-4">
        <h2 class="mb-4 text-lg font-medium">
            More {{ $job->employer->company_name }} Jobs
        </h2>

        <div class="text-sm">
            @foreach($job->employer->jobs as $otherJob)
                <div class="flex mb-4 justify-between">
                    <div>
                        <div class="text-slate-700">
                            <a href="{{ route('jobs.show', $otherJob) }}">
                                {{ $otherJob->title }}
                            </a>
                        </div>
                        <div class="text-xs">
                            {{ $otherJob->created_at->diffForHumans() }}
                        </div>
                    </div>
                    <div class="text-xs">
                        ${{ number_format($otherJob->salary) }}
                    </div>
                </div>
            @endforeach
        </div>
    </x-card>
</x-layout>
```

---

## 4. job_application/create.blade.php

**Location:** `www/app/resources/views/job_application/create.blade.php`

```php
<x-layout>
    <x-breadcrumbs class="mb-4" 
                   :links="['Jobs' => route('jobs.index'), $job->title => route('jobs.show', $job), 'Apply' => '#']"/>

    <x-job-card :job="$job"/>
    
    <x-card>
        <h2 class="mb-4 text-lg font-medium">
            Your Job Application
        </h2>

        <form action="{{ route('jobs.applications.store', $job) }}" method="POST"
              enctype="multipart/form-data">
            @csrf
            <div class="mb-4">
                <x-label for="expected_salary" :required="true">Expected Salary</x-label>
                <x-text-input type="number" name="expected_salary"/>
            </div>

            <div class="mb-4">
                <x-label for="cv" :required="true">Upload CV (PDF only, max 2MB)</x-label>
                <x-text-input type="file" name="cv"/>
            </div>

            <x-button class="w-full">Submit Application</x-button>
        </form>
    </x-card>
</x-layout>
```

---

## 5. my_applications/index.blade.php

**Location:** `www/app/resources/views/my_applications/index.blade.php`

```php
<x-layout>
    <x-breadcrumbs class="mb-4" :links="['My Job Applications' => '#']"/>

    @forelse($applications as $application)
        <x-job-card :job="$application->job">
            <div class="flex items-center justify-between text-xs text-slate-500">
                <div>
                    <div>
                        Applied {{ $application->created_at->diffForHumans() }}
                    </div>
                    <div>
                        Other {{ Str::plural('applicant', $application->job->job_applications_count - 1) }}: 
                        {{ $application->job->job_applications_count - 1 }}
                    </div>
                    <div>
                        Your asking salary: ${{ number_format($application->expected_salary) }}
                    </div>
                    <div>
                        Average asking salary: ${{ number_format($application->job->job_applications_avg_expected_salary) }}
                    </div>
                </div>
                <div>
                    <form action="{{ route('my-applications.destroy', $application) }}" method="POST">
                        @csrf
                        @method('DELETE')
                        <x-button>Cancel Application</x-button>
                    </form>
                </div>
            </div>
        </x-job-card>
    @empty
        <div class="rounded-md border border-dashed border-slate-300 p-8">
            <div class="text-center font-medium">No job applications yet</div>
            <div class="text-center">
                Go find some jobs <a class="text-indigo-500 hover:underline" href="{{ route('jobs.index') }}">here!</a>
            </div>
        </div>
    @endforelse
</x-layout>
```

---

## 6. employer/create.blade.php

**Location:** `www/app/resources/views/employer/create.blade.php`

```php
<x-layout>
    <h1 class="my-16 text-center text-4xl font-medium text-slate-600">Register as Employer</h1>
    
    <x-card class="py-8 px-16">
        <form action="{{ route('employer.store') }}" method="POST">
            @csrf
            <div class="mb-4">
                <x-label for="company_name" :required="true">Company Name</x-label>
                <x-text-input name="company_name"/>
            </div>

            <x-button class="w-full">Register</x-button>
        </form>
    </x-card>
</x-layout>
```

---

## 7. my_job/index.blade.php

**Location:** `www/app/resources/views/my_job/index.blade.php`

```php
<x-layout>
    <x-breadcrumbs class="mb-4" :links="['My Jobs' => '#']"/>

    <div class="mb-8 text-right">
        <x-link-button href="{{ route('my-jobs.create') }}">Add New Job</x-link-button>
    </div>

    @forelse($jobs as $job)
        <x-job-card :job="$job">
            <div class="text-xs text-slate-500">
                @forelse($job->jobApplications as $application)
                    <div class="mb-4 flex items-center justify-between">
                        <div>
                            <div>{{ $application->user->name }}</div>
                            <div>
                                Applied {{ $application->created_at->diffForHumans() }}
                            </div>
                            <div>
                                Expected salary: ${{ number_format($application->expected_salary) }}
                            </div>
                        </div>
                    </div>
                @empty
                    <div>No applicants yet.</div>
                @endforelse

                <div class="flex space-x-2 mt-4">
                    <x-link-button href="{{ route('my-jobs.edit', $job) }}">Edit</x-link-button>
                    <form action="{{ route('my-jobs.destroy', $job) }}" method="POST">
                        @csrf
                        @method('DELETE')
                        <x-button>Delete</x-button>
                    </form>
                </div>
            </div>
        </x-job-card>
    @empty
        <div class="rounded-md border border-dashed border-slate-300 p-8">
            <div class="text-center font-medium">
                No jobs yet.
            </div>
            <div class="text-center">
                Post your first job <a class="text-indigo-500 hover:underline" href="{{ route('my-jobs.create') }}">here!</a>
            </div>
        </div>
    @endforelse
</x-layout>
```

---

## 8. my_job/create.blade.php

**Location:** `www/app/resources/views/my_job/create.blade.php`

```php
<x-layout>
    <x-breadcrumbs class="mb-4" :links="['My Jobs' => route('my-jobs.index'), 'Create' => '#']"/>

    <x-card class="mb-8">
        <form action="{{ route('my-jobs.store') }}" method="POST">
            @csrf
            <div class="mb-4 grid grid-cols-2 gap-4">
                <div>
                    <x-label for="title" :required="true">Job Title</x-label>
                    <x-text-input name="title"/>
                </div>
                <div>
                    <x-label for="location" :required="true">Location</x-label>
                    <x-text-input name="location"/>
                </div>
                <div class="col-span-2">
                    <x-label for="salary" :required="true">Salary</x-label>
                    <x-text-input name="salary" type="number"/>
                </div>

                <div class="col-span-2">
                    <x-label for="description" :required="true">Description</x-label>
                    <x-text-input name="description" type="textarea"/>
                </div>

                <div>
                    <x-label for="experience" :required="true">Experience</x-label>
                    <x-radio-group name="experience" :value="old('experience')" :allOption="false"
                           :options="array_combine(array_map('ucfirst', \App\Models\Job::$experience), \App\Models\Job::$experience)"/>
                </div>

                <div>
                    <x-label for="category" :required="true">Category</x-label>
                    <x-radio-group name="category" :value="old('category')" :allOption="false" 
                                   :options="\App\Models\Job::$category"/>
                </div>

                <div class="col-span-2">
                    <x-button class="w-full">Create Job</x-button>
                </div>
            </div>
        </form>
    </x-card>
</x-layout>
```

---

## 9. my_job/edit.blade.php

**Location:** `www/app/resources/views/my_job/edit.blade.php`

```php
<x-layout>
    <x-breadcrumbs class="mb-4" :links="['My Jobs' => route('my-jobs.index'), 'Edit Job' => '#']"/>

    <x-card class="mb-8">
        <form action="{{ route('my-jobs.update', $job) }}" method="POST">
            @csrf
            @method('PUT')

            <div class="mb-4 grid grid-cols-2 gap-4">
                <div>
                    <x-label for="title" :required="true">Job Title</x-label>
                    <x-text-input name="title" :value="$job->title"/>
                </div>
                <div>
                    <x-label for="location" :required="true">Location</x-label>
                    <x-text-input name="location" :value="$job->location"/>
                </div>
                <div class="col-span-2">
                    <x-label for="salary" :required="true">Salary</x-label>
                    <x-text-input name="salary" type="number" :value="$job->salary"/>
                </div>

                <div class="col-span-2">
                    <x-label for="description" :required="true">Description</x-label>
                    <x-text-input name="description" type="textarea" :value="$job->description"/>
                </div>

                <div>
                    <x-label for="experience" :required="true">Experience</x-label>
                    <x-radio-group name="experience" :value="$job->experience" :allOption="false"
                           :options="array_combine(array_map('ucfirst', \App\Models\Job::$experience), \App\Models\Job::$experience)"/>
                </div>

                <div>
                    <x-label for="category" :required="true">Category</x-label>
                    <x-radio-group name="category" :value="$job->category" :allOption="false" 
                                   :options="\App\Models\Job::$category"/>
                </div>

                <div class="col-span-2">
                    <x-button class="w-full">Update Job</x-button>
                </div>
            </div>
        </form>
    </x-card>
</x-layout>
```

---

# Configuration Files

## Update .env

Make sure these are set in `www/app/.env`:

```env
DB_CONNECTION=pgsql
DB_HOST=postgres
DB_PORT=5432
DB_DATABASE=laravel
DB_USERNAME=postgres
DB_PASSWORD=password

CACHE_DRIVER=redis
SESSION_DRIVER=redis
REDIS_HOST=redis
REDIS_PORT=6379
```

---

## Summary

**Total Files to Create/Edit:**
- ✅ 6 Controllers
- ✅ 2 Policies
- ✅ 1 Request + 1 Middleware
- ✅ 4 Component Classes
- ✅ 10 Component Views
- ✅ 9 Page Views
- ✅ Configuration updates

**After copying all code:**

```powershell
# Clear cache
docker-compose exec php_fpm php artisan config:clear
docker-compose exec php_fpm php artisan cache:clear
docker-compose exec php_fpm php artisan view:clear

# Build assets
docker-compose run --rm npm run build

# Access application
http://localhost
```

**Login:**
- Email: `test@user.com`
- Password: `password`

---

**🎉 Your Laravel Job Board is now complete!**
