[SRS(Cse327-Section.07-Group.8).pdf](https://github.com/Nafiziqbal-Perdita/cse327-project-/files/12411489/SRS.Cse327-Section.07-Group.8.pdf)
Software Requirements Specification
for
Organic Food Ecommerce System
Prepared by:
Md. Waliur Rahman - 2011306042
Nafiz Iqbal - 2011765042
Iftekhar Mahmud alvy - 2011922042
Nahid hassan - 2031269642
Md Mahamudul karim - 2012403042
North South University
Software Engineering (CSE - 327)
22th August 20231
Contents
1 Introduction
2
1.1Purpose . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .2
1.2Intended Audience . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .2
1.3Intended Use . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .2
1.4Product Scope . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .3
1.5Risk Definition . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .3
2 Overall Description
4
2.1User Classes and Characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .4
2.2User Needs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .4
2.3Operating Environment . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .5
2.4Constraints . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .5
2.5Assumptions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .5
3 Requirements
6
3.1Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .6
3.2Non Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .82
Chapter 1
Introduction
Welcome to OrganicFood, an innovative E-commerce platform that brings the natural goodness of organic
products right to your doorstep. Our purpose is to provide a convenient and reliable online marketplace for
health-conscious individuals seeking high-quality, certified organic food products. In a world where wellness
and sustainability take center stage, OrganicFood emerges as a dedicated destination for those who prioritize
nourishing their bodies and supporting environmentally friendly practices.
1.1
Purpose
At OrganicFood, our purpose is to bridge the gap between consumers and ethically produced, organic food
options. We strive to empower individuals who seek to embrace a healthier lifestyle by offering a curated
selection of high-quality, chemical-free, and sustainably harvested food products. Our mission is to foster a
community that values the importance of nourishing the body while respecting the Earth’s resources.
1.2
Intended Audience
Nurturing Wellness Seekers: OrganicFood is meticulously crafted with our intended audience in mind: in-
dividuals who are committed to leading a healthy lifestyle and are discerning about the quality of the food
they consume. Whether you’re an urban professional with a busy schedule, a family focused on providing
wholesome meals, or an avid fitness enthusiast aiming to optimize your nutrition, our platform caters to your
needs. We understand that our audience seeks products that align with their values and contribute to their
overall well-being.
1.3
Intended Use
Empowering Health Choices: At OrganicFood, our primary goal is to empower our customers to make informed
and health-conscious choices. By offering a curated selection of organic food items, we enable our users to
access products that are free from synthetic pesticides, genetically modified organisms (GMOs), and artificial
additives. Through our user-friendly interface and detailed product information, customers can confidently
navigate our platform, making choices that resonate with their personal dietary preferences and nutritional
goals.Chapter 1: Introduction
1.4
3
Product Scope
A Bounty of Organic Offerings: Our product scope encompasses a wide range of organic offerings, spanning
fresh produce, pantry staples, dairy alternatives, gluten-free options, sustainably sourced meats, and much
more. From crisp, seasonal vegetables to handcrafted artisanal goods, OrganicFood is a treasure trove of
products that cater to diverse tastes and dietary requirements. We collaborate directly with trusted organic
farms, producers, and vendors to ensure the authenticity and quality of each item we offer.
1.5
Risk Definition
Quality and Transparency: In the world of E-commerce, quality and transparency are paramount. At Organ-
icFood, we understand the concerns surrounding online purchases, especially when it comes to consumables.
Our commitment to risk definition involves stringent quality control measures at every step of the supply chain.
We work closely with our suppliers to guarantee that the organic certifications of products are verifiable and
up to date. Furthermore, our transparent labeling and detailed product descriptions provide customers with
the information they need to make educated choices, mitigating the risk of dissatisfaction.4
Chapter 2
Overall Description
We are going to build a web based application that will provide connecting health and convenience. The
Organic Food eCommerce website offers customers a seamless and efficient way to shop for organic products
from a diverse range of categories, including fresh produce and more. The website operates with the primary
goal of enhancing the shopping experience for health-conscious individuals and supporting local organic farmers
and businesses. The Organic food eCommerce website aims to provide a convenient and user-friendly platform
for customers to order organic foods online.
2.1
User Classes and Characteristics
2.1: User Classes and Characteristics
The Organic Food eCommerce website is designed to cater to various user classes, each with distinct charac-
teristics and needs.
• Customers who are health-conscious individuals seeking convenient access to organic foods.
• Local farmers are producers of organic products. They prioritize sustainable agricultural practices and
seek a platform to connect with a broader customer base through the admins.
• Delivery riders are responsible for transporting orders from the sellers to the customers’ doorstep. They
need to ensure timely and accurate deliveries.
• Administrators are the representative of Local farmers and suppliers and are responsible for managing
the platform, overseeing product listings, user accounts, and maintaining the overall functionality and
security of the website.
2.2
User Needs
Customers: Customers need a user-friendly interface to easily browse and search for a diverse range of organic
products. Customers require an intuitive and streamlined process to select products, add them to the cart, and
place orders hassle-free. Customers need secure payment gateways that support various payment methods,
including the Cash on Delivery (COD) option. Customers require responsive customer support channels to
address inquiries, resolve issues, and provide assistance throughout the shopping process. Local Farmers and
Suppliers/admin: Farmers and suppliers contact with the admins to list their products. Admins require tools to
manage their product listings, and remove or add products as needed. Admins need a clear order management
system to process and fulfill customer orders promptly. Admins need the ability to review and approve productChapter 2: Overall Description
5
listings to ensure they meet platform standards. Delivery Riders: Delivery riders require accurate delivery
information, including customer addresses and contact details. Delivery riders need access to optimized routes
for efficient and timely deliveries. Delivery riders require real-time order updates and notifications about new
orders.
2.3
Operating Environment
For the operating environment of an organic food e-commerce platform, we will create a website, so it will be
accessible by any kind of Operating system that has browsing support. We are using a noSql Based database
called cloud firestore to store the data for the website that is a managed platform developed by google. For
the framework of our choice, we are going to use a full-stack framework called Next.js which is a react based
javascript framework that has both frontend and backend capabilities.
2.4
Constraints
We have to think about some limitations and constraints during the development process of the web-app. Such
as:
• The website must be a responsive website - i.e: the layout must be dynamically resizable and should
look good for a multitude of screen sizes (such as Mobile, PC, Tabs etc.)
• We have to develop the website within a short timespan of approximately 3 months.
• The response time and loading time for the website has to be fast in order to deliver an amazing user
experience.
2.5
Assumptions
We can assume some facts before developing this product.
• Internet Access: As this will be a website, we have to assume the user’s device will have an internet
connection to use this service
• Basic Browsing Skill: The user will have to have the skills to browse the website properly and follow the
correct steps in order to use the service.
• Accurate Delivery information: For the users to receive the ordered products, they must provide accurate
delivery information and details during the order.6
Chapter 3
Requirements
3.1
Functional Requirements
1. User Authentication
• Requirement: As a user, I want to log in with my account or sign up if I’m new to access the app.
• Confirmation:
1. Users can log in using their existing credentials or register for a new account.
1. 2.Successful login or registration grants access to the app’s Features.
2. Home Page Access
• Requirement: Upon authentication, the app should take users to the home page.
• Confirmation:
1. After logging in or signing up, users are directed to the home page where they can begin their journey.
3. Product Search
• Requirement: Users should be able to easily find organic fruits and vegetables by using a search bar.
• Confirmation:
1. The search bar should provide relevant results based on user input, simplifying the product discovery
process.
4. Homepage Options
• Requirement: On the home page, users should have access to seven key options: My Cart, Shopping
List, Saved List, Offers, Fruits, Vegetables, and All Products.
• Confirmation:Chapter 3: Requirements
7
1. These options are prominently displayed and accessible on the home page for convenient navigation.
5. Cart Management
• Requirement: In the My Cart section, users can freely select products, adjust quantities, and view the
total cost of their selected items.
• Confirmation:
1. Users have the ability to add or remove items from the cart, as well as update item quantities according
to their Preferences.
6. Checkout and Payment
• Requirement: Users can seamlessly proceed to checkout from the cart, providing necessary delivery
information and confirming their order.
• Confirmation:
1. Users can enter delivery details, such as location, to ensure successful product delivery.
2. Clicking the "Confirm Purchase" button securely finalizes the order and guides users to the payment
process.
7. Shopping List Review
• Requirement: In the Shopping List section, users can monitor the status of their confirmed orders
currently in the delivery process.
• Confirmation:
1. Users can conveniently check the status of their confirmed orders, ensuring transparency and peace of
mind.
8. Saved List Access
• Requirement: In the Saved List section, users can access and review products they have saved for future
purchases.
• Confirmation:
1. Users can effortlessly view and purchase items from their saved list, streamlining the shopping experience.
9. Offers and Discounts
• Requirement: In the Offers section, users can explore and take advantage of special offers and coupons
to enjoy discounted product prices.
• Confirmation:
1. Users are presented with the latest offers and discounts to enhance their shopping experience.Chapter 3: Requirements
8
10. Fruit and Vegetable Selection
• Requirement: In the Fruits and Vegetables sections, users can easily browse and discover a wide variety
of fruits and vegetables.
• Confirmation:
1. Users can conveniently access categorized lists of fruits and vegetables, facilitating product selection.
11. Comprehensive Product Catalog
• Requirement: In the All Products section, users can access a comprehensive catalog featuring all available
products, including fruits and vegetables.
• Confirmation:
1. 1. Users have access to a unified catalog showcasing the complete range of products offered by the app.
12. Admin Functions
• Requirement: An admin user should have special privileges to view user orders, add, remove, or edit
items, and manage app content.
• Confirmation:
1. The admin user can access an admin dashboard to view user orders and manage items.
2. Admin can add new items, remove existing ones, and edit descriptions or prices.
3. Admin can access a content management system to update app content such as offers, promotions, and
announcements.
3.2
Non Functional Requirements
Performance and Scalability:
• The app should seamlessly handle a substantial number of concurrent users, ensuring a smooth shopping
experience.
• User interactions and page loading times should remain below 5-10 seconds, guaranteeing a responsive
and efficient user experience.
• Security and Data Protection:
• Robust security measures should be in place to safeguard user data and payment information, ensuring
the highest level of confidentiality.
• User authentication and authorization procedures should be stringent to prevent unauthorized access
and account breaches.
• User Interface and Responsiveness:
• The user interface should be intuitively designed, prioritizing user- friendliness for users of all levels of
expertise.
• The app should exhibit responsive behavior, adapting to various devices and screen sizes to accommodate
a broad user base.