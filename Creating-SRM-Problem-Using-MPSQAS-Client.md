# Create and test problem
## Create the SRM Problem
1.Run mpsqas-client/mpsqas.bat (or mpsqas.sh). Uncheck “Use SSL”, login as **_sandking/password_**

![mpsqas_client_login](https://cloud.githubusercontent.com/assets/231750/5612491/a7541f1e-94fb-11e4-81e6-54814187dee9.png)

2.Click “Problems” -> “Main Individual Problem Room”, then click “Create Problem” button.
 
![create_problem](https://cloud.githubusercontent.com/assets/231750/5612489/a73115be-94fb-11e4-85de-f2c89460721b.png)

3.Input
* “Class Name” as “TestProblem”
* “Method Name” as “sum”
* “Parameters” as “int A, int B”
* “Returns” as “int”
* “Round Type” as “Individual Problem Round”

“Division 2” and “Easy” Then click “Submit” button.
 
![submit_new_problem](https://cloud.githubusercontent.com/assets/231750/5612490/a733bd0a-94fb-11e4-891a-d45d80d45849.png)

4.Click “Problems” -> “Main Individual Problem Room”, then “Select the TestProblem”, Click “View Problem” button 
 
![view_problem](https://cloud.githubusercontent.com/assets/231750/5612492/a75b00d6-94fb-11e4-811b-ce1076a510eb.png)

5.The definition is almost ready, just select problem type with “Simple Math”
 
![problem_type](https://cloud.githubusercontent.com/assets/231750/5612487/a71d0efc-94fb-11e4-8eea-aeb96bd94d7e.png)

6.Now we need to edit the Introduction, Notes, Constraints,  you can following the snapshots or fill anything you like
 
![introduction](https://cloud.githubusercontent.com/assets/231750/5612488/a71e2fee-94fb-11e4-9dc6-19562692aa95.png)

![constraints](https://cloud.githubusercontent.com/assets/231750/5612486/a71c4a58-94fb-11e4-9882-5882ef7f39da.png)

Click the “Save Statement” in the right part of panel

7.Click the “Statement Preview”, and click “Generate Preview”, you can see the following problem statement
 
![generate_preview](https://cloud.githubusercontent.com/assets/231750/5612485/a704c4c8-94fb-11e4-94eb-8185aa22db19.png)

Don’t forget to submit the problem again
## Publish the problem
1.Logout and Login as “heffan/password”.

2.Click “Admin” -> “Pending Single Problems”, then select the problem and Click “View Problem”

 ![view_problem_1](https://cloud.githubusercontent.com/assets/231750/5612484/a703dcde-94fb-11e4-8041-2c1e3fce1d80.png)

3.Click “Admin” tab, and select Status to “Final Testing”, then select user “lightspeed” and click “Add” to assign him as a tester, and then click “Save Changes”

 ![final_testing](https://cloud.githubusercontent.com/assets/231750/5612483/a7018768-94fb-11e4-8085-ce6b0b1aa985.png)

## Create problem solution
1.Logout and Login as “sandking/password”.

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
 
![problem_solution](https://cloud.githubusercontent.com/assets/231750/5612480/a6e28a52-94fb-11e4-9daf-735539931c98.png)

3.Go to “Test Data” tab, add at least 5 test cases, make 2 of them as an example, click “Submit” make sure the problem can be submitted successfully.
 
![test_data](https://cloud.githubusercontent.com/assets/231750/5612482/a6e61d52-94fb-11e4-84e4-d549fa3fd624.png)

## Test Java in mpsqas client
1.Logout and Login as “lightspeed/password”.
2.Click “Problems” -> “Main Individual Problem Room”, then click “View Problem” button 
 
![view_problem_java](https://cloud.githubusercontent.com/assets/231750/5612481/a6e57780-94fb-11e4-8383-b48d15b3ab6b.png)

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

![problem_solution_java](https://cloud.githubusercontent.com/assets/231750/5612478/a6d25ab0-94fb-11e4-8ba2-89f214193b83.png)

4.Go to “Test Data” tab, and select one example test data, click “Test”
 
![test_data_java](https://cloud.githubusercontent.com/assets/231750/5612479/a6d26d0c-94fb-11e4-8902-ce409be3c1ed.png)

5.You can reduce the values of “execution time limit” or “memory limit” as user “sandking/password”, and click “Save Statement”, you can first set Time limit = 1 Memory limit = default, and then Time limit = default and Memory limit = 12
 
![definition_change_java](https://cloud.githubusercontent.com/assets/231750/5612477/a6d062dc-94fb-11e4-8513-c86e431dd060.png)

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