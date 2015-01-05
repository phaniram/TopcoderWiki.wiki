# Create and test problem
## Create the SRM Problem
1.Run mpsqas-client/mpsqas.bat (or mpsqas.sh). Uncheck “Use SSL”, login as **_sandking/password_**

![mpsqas_client_login](https://cloud.githubusercontent.com/assets/231750/5619552/243941f6-9549-11e4-9cdc-cf4e0ae184b2.PNG)

2.Click “Problems” -> “Main Individual Problem Room”, then click “Create Problem” button.
 
![create_problem](https://cloud.githubusercontent.com/assets/231750/5619549/24135626-9549-11e4-804c-4b6607fb8bb8.PNG)

3.Input
* “Class Name” as “TestProb”
* “Method Name” as “sum”
* “Parameters” as “int A, int B”
* “Returns” as “int”
* “Round Type” as “Individual Problem Round”

“Division 2” and “Easy” Then click “Submit” button.
 
![submit_new_problem](https://cloud.githubusercontent.com/assets/231750/5619940/bb475ff8-954c-11e4-850c-1dd49fd8425d.PNG)

4.Click “Problems” -> “Main Individual Problem Room”, then “Select the TestProblem”, Click “View Problem” button 
 
![view_problem](https://cloud.githubusercontent.com/assets/231750/5619563/24a3f5e6-9549-11e4-90a6-1c674f0170b1.PNG)

5.The definition is almost ready, just select problem type with “Simple Math”
 
![problem_type](https://cloud.githubusercontent.com/assets/231750/5619556/246e5cba-9549-11e4-970c-a3a874e58956.PNG)

6.Now we need to edit the Introduction, Notes, Constraints,  you can following the snapshots or fill anything you like
 
![introduction](https://cloud.githubusercontent.com/assets/231750/5619551/2438f5de-9549-11e4-9f0b-01786ebf350a.PNG)

![constraints](https://cloud.githubusercontent.com/assets/231750/5619548/23e61d0a-9549-11e4-8b15-7db724c7a9f9.PNG)

Click the “Save Statement” in the right part of panel

7.Click the “Statement Preview”, and click “Generate Preview”, you can see the following problem statement
 
![generate_preview](https://cloud.githubusercontent.com/assets/231750/5619554/243da976-9549-11e4-909e-8a7d2cdc93e9.PNG)

Don’t forget to submit the problem again
## Publish the problem
1.Logout and Login as **_heffan/password_**.

2.Click “Admin” -> “Pending Single Problems”, then select the problem and Click “View Problem”

![view_problem_1](https://cloud.githubusercontent.com/assets/231750/5619560/2471f41a-9549-11e4-825b-464d3a0dab29.PNG)

3.Click “Admin” tab, and select Status to “Final Testing”, then select user “lightspeed” and click “Add” to assign him as a tester, and then click “Save Changes”

![final_testing](https://cloud.githubusercontent.com/assets/231750/5619553/243d0598-9549-11e4-8785-4599fec2173d.PNG)

## Create problem solution
1.Logout and Login as **_sandking/password_**.

2.View the same problem, go to “Solution” tab, and paste following code to the text area and click “compile”

	public class TestProb {
	    public String checkData(int A, int B) {
	        if (A < 1 || A > 100) return "A must be between 1 and 100, inclusive.";
	        if (B < 1 || B > 100) return "B must be between 1 and 100, inclusive.";
	        return "";
	    }

	    public int sum(int A, int B) {
	        return A + B;
	    }
	}
 
![problem_solution](https://cloud.githubusercontent.com/assets/231750/5619557/246ebd86-9549-11e4-90da-56ddd626709f.PNG)

3.Go to “Test Data” tab, add at least 5 test cases, make 2 of them as an example, click “Submit” make sure the problem can be submitted successfully.
 
![test_data](https://cloud.githubusercontent.com/assets/231750/5619559/24704840-9549-11e4-8c9b-a79348d16562.PNG)

## Test Java in mpsqas client
1.Logout and Login as **_lightspeed/password_**.

2.Click “Problems” -> “Main Individual Problem Room”, then click “View Problem” button 
 
![view_problem_java](https://cloud.githubusercontent.com/assets/231750/5619562/24a3698c-9549-11e4-905e-d0f06b5838f8.PNG)

3.Go to “Solution” tab, Select language with “Java”, paste following code and click “Compile”
 
    public class TestProb {
        public int sum(int A, int B) {
        		/*
        		uncomment to test with time limit and memory limit*/
        		int size = 3000;
        		String[][] bb = new String[size][size];
        		for(int i=0;i<size;i++) 
        			for(int j=0;j<size;j++) {
    					bb[i][j] = "bbbbbbbbbbb";
        		}
        		
                return A+B;
            }
    }

![problem_solution_java](https://cloud.githubusercontent.com/assets/231750/5619555/243f2ad0-9549-11e4-8052-2f4c5d84d066.PNG)

4.Go to “Test Data” tab, and select one example test data, click “Test”
 
![test_data_java](https://cloud.githubusercontent.com/assets/231750/5619561/24732682-9549-11e4-8005-7b7bdab10160.PNG)

5.You can reduce the values of “execution time limit” or “memory limit” as user **_sandking/password_**, and click “Save Statement”, you can first set Time limit = 1 Memory limit = default, and then Time limit = default and Memory limit = 12
 
![definition_change_java](https://cloud.githubusercontent.com/assets/231750/5619550/2438972e-9549-11e4-8c7c-567a5de80411.PNG)

6.We can see the result of Time limit with 1 millsecond
 
![retest_data_java](https://cloud.githubusercontent.com/assets/231750/5612474/a6a687aa-94fb-11e4-9b5b-9ecef39d0a63.png)

7.We can see the result of Memory limit with 12 MB
 
![retest_result_java](https://cloud.githubusercontent.com/assets/231750/5612476/a6ad13cc-94fb-11e4-8050-d6a11b665fcd.png)

## Test C++ in mpsqas client
1.Paste following code and click “Compile”, “Test”

    #include <iostream>
    #include <vector>
    #include <string>
    using namespace std;

    const int size = 6000;
    int bb[size][size];
    class TestProb {
        public:
            int sum(int A, int B) {
            	/*
        		uncomment to test with time limit and memory limit*/

        		for(int i=0;i<size;i++) 
        			for(int j=0;j<size;j++) {
    					bb[i][j] = i+j;
        		}
                return A+B;
            }
    };
2.Please refer to section 5.4 to adjust the Time limit and Memory limit, we can see the result:
3.See the time limit with 1 millisecond

![limit_result_cpp](https://cloud.githubusercontent.com/assets/231750/5612475/a6ac52fc-94fb-11e4-92a8-97083b9ab26c.png)

4.See the memory limit with 12MB

![limit_result_cpp](https://cloud.githubusercontent.com/assets/231750/5612475/a6ac52fc-94fb-11e4-92a8-97083b9ab26c.png)
 
## Test Python in mpsqas client
1.Paste following code and click “Compile”, “Test”

	class TestProb:
	    def sum(self, A, B):
	        a=[] 
	        for i in range(3000): 
	            a.append([]) 
	            for j in range(3000): 
	                a[i].append("aaaaaa") 
	        return A+B

2.See the time limit with 1 millisecond, the snapshot is same with C++, so I will not repeat here again.
3.See the memory limit with 12MB
 
![limits_python](https://cloud.githubusercontent.com/assets/231750/5612472/a6a1d5de-94fb-11e4-843b-3d9f98567a35.png)

## Test CSharp in mpsqas client
1.Paste following CSharp code and click “Compile”, “Test”

    using System;
    class TestProb
    {
        public int sum(int A, int B) {
        	int[,] bb = new int[7000, 7000];
        	for (int i=0;i<7000;i++)
            {
                for (int j=0;j<7000;j++)
                {
                    bb[i,j] = i+j;
                }
                for (int j=0;j<7000;j++)
                {
                    bb[i,j] = i*j;
                }
                for (int j=0;j<7000;j++)
                {
                    bb[i,j] = i-j;
                }
            }
        	return A+B;
        }
    }

2.See the Time limit with 1 millisecond

 ![limits_csharp](https://cloud.githubusercontent.com/assets/231750/5612471/a69d9e88-94fb-11e4-9685-bfbcb67f4ad8.png)
 
3.See the memory with 12MB, you must enlarge the two- dimension array size to 20000, then you will see:
 
![limits_oom_csharp](https://cloud.githubusercontent.com/assets/231750/5612473/a6a1c7d8-94fb-11e4-91fe-76547d0d6c55.png)

## Test VB.net in mpsqas client
1.Paste following vb code and click “Compile”, “Test”

	Class TestProb
	    Public Function sum(ByVal A As Integer, ByVal B As Integer) As Integer
	    	Dim bb(7000, 7000) As Integer
	    	For i As Integer = 1 To 7000
			    For j As Integer = 1 To 7000
			    	bb(i,j) = i + j
			    Next
			Next

			For i As Integer = 1 To 7000
			    For j As Integer = 1 To 7000
			    	bb(i,j) = i * j
			    Next
			Next

			For i As Integer = 1 To 7000
			    For j As Integer = 1 To 7000
			    	bb(i,j) = i - j
			    Next
			Next
			Return A + B
	    End Function
	End Class

2.The output is same as csharp, so I will not duplicate here.