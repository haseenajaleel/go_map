package main
import "fmt"
type Student struct{
				name string
				id int
				subject string
				number int
			}
func main(){
	var students []Student
	var choice int
	for {
		fmt.Println("hey what going to do:")
		fmt.Println("enter your choice 1,2,3,4")
		fmt.Scan(&choice)
		switch choice {
		case 1:		
			var student Student
			fmt.Println("enter the student name:")
			fmt.Scan(&student.name)
			fmt.Println("enter the student subject:")
			fmt.Scan(&student.subject)
			fmt.Println("enter the student id:")
			fmt.Scan(&student.id)
			fmt.Println("enter the student phone number")
			fmt.Scan(&student.number)
			students=append(students,student)
		case 2:var found bool
			found=false
			var id int
			fmt.Println("enter the student_id: ")
			fmt.Scan(&id)
			for _,student :=range students{
				if student.id==id{
					fmt.Println("student is found")
					fmt.Println(student.name)
					found=true
						break
				}}
				if found==false{
			fmt.Println("not found it")
				}
		case 3:
			if len(students)==0{
				fmt.Println("no records")
			}else{
			for _,student :=range students{
			fmt.Println("ID:", student.id)
			fmt.Println("Name:", student.name)
			fmt.Println("Phone:", student.number)
			fmt.Println("Subject:", student.subject)
			fmt.Println("----------------")
		}}
		case 4:
    var id int
    var deleted bool
    fmt.Println("enter the student_id:")
    fmt.Scan(&id)
    for i, student := range students {
        if student.id == id {
            students = append(students[:i], students[i+1:]...)
            fmt.Println("successfully deleted", student.name)
            deleted = true
            break
        }
    }
    if deleted == false {
        fmt.Println("student not found")
    }
		case 5:
			fmt.Println("Thank You!")
		return
	default:

fmt.Println("Invalid Choice")
	}}}
