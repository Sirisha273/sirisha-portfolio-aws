# Sirisha Portfolio Website

A personal portfolio website built with HTML and CSS, hosted on Amazon S3 and delivered globally through Amazon CloudFront.

## Live Website

https://dh7mxiubams90.cloudfront.net

## Technologies Used

- HTML5
- CSS3
- Amazon S3
- Amazon CloudFront
- GitHub

## Website Sections

- Hero section with name and role
- About Me section
- Projects section with three project cards
- Contact section

## Architecture

User -> Amazon CloudFront -> Amazon S3 Bucket -> index.html and styles.css

CloudFront caches the website files at edge locations, which helps the website load faster for users in different locations. It also provides the website over HTTPS.

## Steps Completed

1. Created the portfolio using index.html and styles.css.
2. Created an Amazon S3 bucket.
3. Uploaded index.html and styles.css to the S3 bucket.
4. Enabled static website hosting in Amazon S3.
5. Created an Amazon CloudFront distribution using the S3 website endpoint as the origin.
6. Set index.html as the default root object in CloudFront.
7. Tested the live CloudFront HTTPS URL.
8. Uploaded the source code to GitHub.

## Project Files

- index.html - Main structure and content of the portfolio
- styles.css - Styling, layout, colours, and responsive design
- README.md - Project documentation

## What I Learned

- How static websites are hosted on Amazon S3
- How CloudFront works as a content delivery network
- How to set a default root object in CloudFront
- How to publish and document a project using GitHub
