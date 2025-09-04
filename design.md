# Landing Page Design – One-Stop Career & Education Advisor

## Structure

1. **Hero**
   - Main headline and tagline, bold and center-aligned.
   - Primary CTA: "Start Career Quiz", Secondary CTA: "Browse Colleges".
   - Friendly illustration on right (desktop), or above (mobile).

2. **How It Works**
   - Four-step process, each step as an icon with a brief text.

3. **Key Features**
   - 4 Feature Cards:
     - Smart Aptitude Quiz
     - Government College Finder
     - Career Mapping
     - Scholarship Alerts

4. **Value Section/Impact**
   - Short persuasive text or a testimonial.
   - Can use brief infographics.

5. **Partners & Trust**
   - Logos of Government, NGOs, EdTech contributors.

6. **Footer**
   - Links: About, Contact, Download App, Privacy Policy.

---

## Color System

| Purpose         | Tailwind Code         | Example                                               |
|-----------------|----------------------|-------------------------------------------------------|
| Primary Blue    | `bg-blue-600`        | Action buttons, core highlights                       |
| Accent Indigo   | `bg-indigo-500`      | Feature cards, step icons                             |
| Slate Text      | `text-slate-800`     | Main copy, navigation                                 |
| Light Gray      | `bg-slate-100`       | Section backgrounds, cards                            |
| White           | `bg-white`           | Main backgrounds                                      |
| Success/Green   | `text-emerald-500`   | Checkmarks, positives                                 |
| Warning/Amber   | `text-amber-500`     | Alerts/messages/icons                                 |
| Error/Red       | `text-red-500`       | Errors, validation                                    |
| Footer/Overlay  | `bg-slate-900`       | Footer                                                |

---

## Key Tailwind Classes

- **Headings:** `text-3xl md:text-5xl font-extrabold text-blue-600`
- **Subheading:** `text-lg md:text-xl text-slate-600`
- **Button:** `bg-blue-600 hover:bg-blue-700 text-white font-semibold px-6 py-3 rounded-lg shadow transition`
- **Cards:** `bg-white rounded-xl p-6 border border-slate-200 shadow-md`
- **Section Wrap:** `bg-slate-100 py-12 md:py-20`
- **Footer:** `bg-slate-900 text-white text-center py-8 mt-12`

---
## Example Component Layouts

### Hero
```jsx
<section className="py-16 md:py-24 bg-white">
    <div className="container mx-auto px-4 md:px-6 flex flex-col md:flex-row items-center">
        <div className="md:w-1/2 text-center md:text-left mb-10 md:mb-0">
            <h1 className="text-3xl md:text-5xl font-extrabold text-blue-600 mb-4">
                Find Your Perfect Career Path
            </h1>
            <p className="text-lg md:text-xl text-slate-600 mb-8">
                Discover the right education and career options based on your unique skills and interests
            </p>
            <div className="flex flex-col sm:flex-row justify-center md:justify-start gap-4">
                <button className="bg-blue-600 hover:bg-blue-700 text-white font-semibold px-6 py-3 rounded-lg shadow transition">
                    Start Career Quiz
                </button>
                <button className="bg-white hover:bg-slate-100 text-blue-600 border border-blue-600 font-semibold px-6 py-3 rounded-lg shadow transition">
                    Browse Colleges
                </button>
            </div>
        </div>
        <div className="md:w-1/2">
            <img src="/images/hero-illustration.svg" alt="Career Planning Illustration" className="max-w-full h-auto" />
        </div>
    </div>
</section>
```

### How It Works
```jsx
<section className="bg-slate-100 py-12 md:py-20">
    <div className="container mx-auto px-4 md:px-6">
        <h2 className="text-2xl md:text-4xl font-bold text-center mb-12 text-slate-800">How It Works</h2>
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            {[
                { icon: "quiz", title: "Take the Quiz", description: "Answer questions about your interests and skills" },
                { icon: "analyze", title: "Get Analysis", description: "AI processes your unique profile" },
                { icon: "career", title: "Explore Careers", description: "Discover careers matching your aptitude" },
                { icon: "college", title: "Find Education", description: "Connect with the right colleges and courses" }
            ].map((step, index) => (
                <div key={index} className="flex flex-col items-center text-center">
                    <div className="bg-indigo-500 text-white p-4 rounded-full w-16 h-16 flex items-center justify-center mb-4">
                        <span className="text-xl font-bold">{index + 1}</span>
                    </div>
                    <h3 className="text-xl font-semibold mb-2 text-slate-800">{step.title}</h3>
                    <p className="text-slate-600">{step.description}</p>
                </div>
            ))}
        </div>
    </div>
</section>
```

### Key Features
```jsx
<section className="py-12 md:py-20">
    <div className="container mx-auto px-4 md:px-6">
        <h2 className="text-2xl md:text-4xl font-bold text-center mb-12 text-slate-800">Key Features</h2>
        <div className="grid grid-cols-1 md:grid-cols-2 gap-8">
            {[
                { 
                    title: "Smart Aptitude Quiz", 
                    description: "AI-driven assessment to identify your strengths and interests",
                    icon: "quiz" 
                },
                { 
                    title: "Government College Finder", 
                    description: "Comprehensive database of government-approved institutions",
                    icon: "college" 
                },
                { 
                    title: "Career Mapping", 
                    description: "Visualize potential career paths based on your profile",
                    icon: "map" 
                },
                { 
                    title: "Scholarship Alerts", 
                    description: "Personalized notifications for relevant scholarships",
                    icon: "alert" 
                }
            ].map((feature, index) => (
                <div key={index} className="bg-white rounded-xl p-6 border border-slate-200 shadow-md flex">
                    <div className="bg-indigo-500 text-white p-3 rounded-lg mr-4">
                        <span className="text-xl">[Icon]</span>
                    </div>
                    <div>
                        <h3 className="text-xl font-semibold mb-2 text-slate-800">{feature.title}</h3>
                        <p className="text-slate-600">{feature.description}</p>
                    </div>
                </div>
            ))}
        </div>
    </div>
</section>
```
 

