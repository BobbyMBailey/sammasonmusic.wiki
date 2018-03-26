# Getting Started

`yarn install`

# Making Changes

## Linting
When you modify CSS, HTML, or Javascript on the site make sure to run `yarn lint` to verify the code complies to the standards set forth. Doing so allows us to focus on Design and Ideas in the Pull Request phase and avoid debates over code style.

CSS Linting is https://github.com/stylelint/stylelint-config-standard

# Adding Demo Pages
Create a page inside of `/demo`

Make sure to do a similar structure of 

```
 <section class="demo-section">
        <div class="demo-section__title">Full Width</div>
        <div class="demo-section__content">
            <!-- Content to demonstrate here -->
        </div>
    </section>
```