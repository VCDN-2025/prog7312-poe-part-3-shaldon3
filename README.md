Municipal Services Application

Overview

The Municipal Services Application is a Windows Forms-based desktop application designed to streamline the reporting, tracking, and management of municipal service requests. The system allows citizens to submit service issues, and administrators to monitor, prioritize, and manage these requests efficiently. Advanced data structures, including graphs and priority queues, are utilized to manage dependencies and prioritize tasks effectively.

This project was developed using C#, .NET Windows Forms, and leverages object-oriented programming principles to ensure modularity and maintainability.

Features

Submit Service Requests: Users can create new service requests with a location, category, and description.

View Service Status: Admins can view all submitted requests, search by request ID, and track request statuses.

Request Dependencies Visualization: Graph-based representation of dependencies between service locations for better operational insight.

Priority Handling: Requests are automatically prioritized using a priority queue (heap), ensuring urgent issues are addressed first.

Persistent Request IDs: Unique IDs are generated for each request and stored persistently.

Sorting and Filtering: Requests can be sorted by date, priority, or ID for faster management.

Intuitive UI: Designed with a futuristic dark theme for readability and ease of use.

Installation

Clone the Repository

git clone https://github.com/<your-username>/MunicipalServicesApp.git


Open in Visual Studio

Open the solution file MunicipalServicesApp.sln.

Ensure you have .NET Desktop Development workload installed.

Build and Run

Press F5 to build and run the application.

Usage

Open the Main Menu.

Navigate to Report Issues to submit new requests.

Navigate to Service Status to view, search, and manage existing requests.

Click Show Request Dependencies to view a graph of location dependencies.

Use the Back button to return to the main menu.

Technology Stack

C# (.NET Framework)

Windows Forms

Object-Oriented Programming (OOP)

Advanced Data Structures: Graphs for location dependencies, Heaps for priority handling.

File Handling: Local storage for request ID persistence.

Key Learnings

Implemented advanced data structures (graphs and heaps) for efficient request management.

Designed an intuitive UI using Windows Forms with modern design principles.

Practiced object-oriented programming by structuring requests and services into classes and methods.

Enhanced problem-solving skills through debugging, managing dependencies, and handling edge cases in request submissions.

Future Improvements

Integration with SQL Server or Azure Database for centralized data storage.

Real-time notifications for urgent service requests using SignalR.

Web-based or mobile version using ASP.NET Core MVC or Xamarin/MAUI.

Enhanced reporting with charts and analytics using LiveCharts.

