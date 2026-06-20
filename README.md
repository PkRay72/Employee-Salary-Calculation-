# Employee-Salary-Calculation-

abstract class Employee
{
    int empId;
    String name;

    // Constructor
    Employee(int empId, String name)
    {
        this.empId = empId;
        this.name = name;
    }

    // Abstract Method
    abstract double calculateSalary();

    // Display Method
    void display()
    {
        System.out.println("Employee ID: " + empId);
        System.out.println("Name: " + name);
    }
}

// Manager Class
class Manager extends Employee
{
    double basicSalary, hra, da;

    Manager(int empId, String name, double basicSalary, double hra, double da)
    {
        super(empId, name);
        this.basicSalary = basicSalary;
        this.hra = hra;
        this.da = da;
    }

    double calculateSalary()
    {
        return basicSalary + hra + da;
    }
}

// Worker Class
class Worker extends Employee
{
    double basicSalary, hoursWorked, hourlyRate;

    Worker(int empId, String name, double basicSalary, double hoursWorked, double hourlyRate)
    {
        super(empId, name);
        this.basicSalary = basicSalary;
        this.hoursWorked = hoursWorked;
        this.hourlyRate = hourlyRate;
    }

    double calculateSalary()
    {
        return basicSalary + (hoursWorked * hourlyRate);
    }
}

// Main Class
class Main
{
    public static void main(String[] args)
    {
        Employee[] emp = new Employee[2];

        emp[0] = new Manager(101, "Rahul", 50000, 10000, 5000);
        emp[1] = new Worker(102, "Aman", 15000, 40, 200);

        for(int i = 0; i < emp.length; i++)
        {
            emp[i].display();
            System.out.println("Salary: " + emp[i].calculateSalary());
            System.out.println("----------------------");
        }
    }
}
