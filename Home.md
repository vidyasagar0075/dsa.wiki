
                                    ## SORTING


Selection sort:

Companies :
Microsoft,Medlife

Input: arr[] = [4, 1, 3, 9, 7] 
Output: [1, 3, 4, 7, 9]
 Explanation: Maintain sorted (in bold) and unsorted subarrays. Select 1. Array becomes 1 4 3 9 7. Select 3. Array becomes 1 3 4 9 7. Select 4. Array becomes 1 3 4 9 7. Select 7. Array becomes 1 3 4 7 9. Select 9. Array becomes 1 3 4 7 9.
Input: arr[] = [10, 9, 8, 7, 6, 5, 4, 3, 2, 1]
 Output: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
Input: arr[] = [38, 31, 20, 14, 30] 
Output: [14, 20, 30, 31, 38]

class Solution {
    void selectionSort(int[] arr) {
        int len = arr.length;
        for(int i = 0;i<len-1;i++){
            int min = i;
            for(int j = i+1;j<len;j++){
                if(arr[min] > arr[j]){
                    min = j;
                }
            }
            
            int temp = arr[min];
            arr[min] = arr[i];
            arr[i] = temp;
        }
    }
}

Bubble sort:
Companies:
Microsoft,Wipro,SAP Labs,Cisco,Nagarro,redBus,Accenture,Huawei

Examples :
Input: arr[] = [4, 1, 3, 9, 7] 
Output: [1, 3, 4, 7, 9]
Input: arr[] = [10, 9, 8, 7, 6, 5, 4, 3, 2, 1] 
Output: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
Input: arr[] = [1, 2, 3, 4, 5] 
Output: [1, 2, 3, 4, 5]
Explanation: An array that is already sorted should remain unchanged after applying bubble sort.

Solution:
// User function Template for Java

class Solution {
    // Function to sort the array using bubble sort algorithm.
    public static void bubbleSort(int arr[]) {
        int len = arr.length;
        for(int i = len-2;i>=0;i--){
            for(int j = i;j<len-1;j++){
                if(arr[j] > arr[j+1]){
                    int temp = arr[j+1];
                    arr[j+1] = arr[j];
                    arr[j] = temp;
                }
            }
        }
    }
}


Insertion sort

Companies:
Microsoft,MAQ Software,Juniper Networks,Cisco,Accenture,Dell,Veritas,Grofers

Input: arr[] = [4, 1, 3, 9, 7] 
Output: [1, 3, 4, 7, 9]
Explanation: The sorted array will be [1, 3, 4, 7, 9].
Input: arr[] = [10, 9, 8, 7, 6, 5, 4, 3, 2, 1] 
Output: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
Explanation: The sorted array will be [1, 2, 3, 4, 5, 6, 7, 8, 9, 10].
Input: arr[] = [4, 1, 9]
 Output: [1, 4, 9]
Explanation: The sorted array will be [1, 4, 9].


class Solution {
    // Please change the array in-place
    public void insertionSort(int arr[]) {
      int len = arr.length;
      for(int i = 0;i<len;i++){
          int j = i;
          while(j>0 && arr[j-1] > arr[j]){
              int temp = arr[j];
              arr[j] = arr[j-1];
              arr[j-1] = temp;
              j--;
          }
      }
    }
}


Merge Sort

Companies:
Paytm,Amazon,Microsoft,Snapdeal,Oracle,Goldman Sachs,Wipro,Qualcomm,BoomerangCommerce,Grofers,Target Corporation,Medlife

Given an array arr[], its starting position l and its ending position r. Sort the array using the merge sort algorithm.
Examples:
Input: arr[] = [4, 1, 3, 9, 7] 
Output: [1, 3, 4, 7, 9]
Input: arr[] = [10, 9, 8, 7, 6, 5, 4, 3, 2, 1] 
Output: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
Input: arr[] = [1, 3 , 2] 
Output: [1, 2, 3] 
Constraints: 1 <= arr.size() <= 105 1 <= arr[i] <= 105

Solution:

class Solution {
    public static void merge(int[] arr,int low,int mid,int high){
        
        ArrayList<Integer> lst = new ArrayList<>();
        
        int left = low;
        int right = mid+1;
        
        while(left <= mid && right <= high){
            if(arr[left] <= arr[right]){
                lst.add(arr[left]);
                left++;
            }
            else{
                lst.add(arr[right]);
                right++;
            }
        }
        
        while(left <= mid){
            lst.add(arr[left]);
            left++;
        }
        while(right <= high){
            lst.add(arr[right]);
            right++;
        }
        for(int i = low;i<=high;i++){
            arr[i] = lst.get(i - low);
        }
    }

    void mergeSort(int arr[], int l, int r) {
        
        if(l >= r)  return;
        
        int len = arr.length;
        int mid = (l + r) / 2;
        
        mergeSort(arr,l,mid);
        mergeSort(arr,mid+1,r);
        merge(arr,l,mid,r);
    }
}







Pascals triangle
118. Pascal's Triangle

Easy

Companies:
Given an integer numRows, return the first numRows of Pascal's triangle.
In Pascal's triangle, each number is the sum of the two numbers directly above it as shown:
￼
 
Example 1:
Input: numRows = 5
Output: [[1],[1,1],[1,2,1],[1,3,3,1],[1,4,6,4,1]]
Example 2:
Input: numRows = 1
Output: [[1]]
  companies:  Amazon ✯   Adobe ✯   Google ✯   Samsung ✯   Capgemini ✯   JPMorgan and Chase   Inca Infotech   ServiceNow   Mindtree   IBM (Phemesoft)   Apple   Grab   TCS   Microsoft   Goldman Sachs   Snapchat   Uber   Yahoo     solution:  class Solution {

    public List<Integer> generateRow(int row){
        List<Integer> temp = new ArrayList<>();
        temp.add(1);
        int ans = 1;
        for(int i = 1;i<row;i++){
            ans = ans * (row-i) / i;
            temp.add(ans);
        }
        return temp;
    }
    public List<List<Integer>> generate(int numRows) {
        List<List<Integer>> ret = new ArrayList<>();
        for(int i = 1;i<=numRows;i++)
            ret.add(generateRow(i));
        

        return ret;
    }
}




31. Next Permutation

Medium

Companies:
 Facebook ✯   Amazon ✯   Microsoft ✯   Adobe ✯   Apple ✯   JPMorgan and Chase   LinkedIn   Bloomberg   TikTok   Google   Yahoo   Uber   DoorDash   Rubrik   Walmart Labs   DE Shaw   ByteDance   Goldman Sachs   Grab   Zoho  


A permutation of an array of integers is an arrangement of its members into a sequence or linear order.
* For example, for arr = [1,2,3], the following are all the permutations of arr: [1,2,3], [1,3,2], [2, 1, 3], [2, 3, 1], [3,1,2], [3,2,1].
The next permutation of an array of integers is the next lexicographically greater permutation of its integer. More formally, if all the permutations of the array are sorted in one container according to their lexicographical order, then the next permutation of that array is the permutation that follows it in the sorted container. If such arrangement is not possible, the array must be rearranged as the lowest possible order (i.e., sorted in ascending order).
* For example, the next permutation of arr = [1,2,3] is [1,3,2].
* Similarly, the next permutation of arr = [2,3,1] is [3,1,2].
* While the next permutation of arr = [3,2,1] is [1,2,3] because [3,2,1] does not have a lexicographical larger rearrangement.
Given an array of integers nums, find the next permutation of nums.
The replacement must be in place and use only constant extra memory.
 
Example 1:
Input: nums = [1,2,3]
Output: [1,3,2]
Example 2:
Input: nums = [3,2,1]
Output: [1,2,3]
Example 3:
Input: nums = [1,1,5]
Output: [1,5,1]
  solution:

class Solution {
    public void nextPermutation(int[] nums) {
        // first the array was given convert this to list

        List<Integer> lst = new ArrayList<>(Arrays.stream(nums).boxed().toList());

        int len = lst.size();
        int ind = -1;
        for(int i = len-2;i>=0;i--){
            if(lst.get(i) < lst.get(i+1)){
                ind = i;
                break;
            }
        }
        if(ind == -1){
            Collections.reverse(lst);
            
        }
        else{
        for(int i = len-1;i>ind;i--){
            if(lst.get(i) > lst.get(ind)){
                int temp = lst.get(i);
                lst.set(i,lst.get(ind));
                lst.set(ind,temp);
                break;
            }
        }

        List<Integer> subLst = lst.subList(ind+1,len);
        Collections.reverse(subLst);
        }

        for(int i = 0;i<len;i++){
            nums[i] = lst.get(i);
        }
        
        
    }
}


53. Maximum Subarray

Medium

Companies: 

 LinkedIn ✯   Amazon ✯   Apple ✯   Microsoft ✯   Adobe ✯   Google   Facebook   Cisco   JPMorgan   Shopee   Bloomberg   Uber   VMware   Oracle   Salesforce   ByteDance   Docusign   Samsung   Goldman Sachs   ServiceNow   Walmart Global Tech   PayTM   Infosys  


Given an integer array nums, find the 
subarray

 with the largest sum, and return its sum.

 
Example 1:
Input: nums = [-2,1,-3,4,-1,2,1,-5,4]
Output: 6
Explanation: The subarray [4,-1,2,1] has the largest sum 6.
Example 2:
Input: nums = [1]
Output: 1
Explanation: The subarray [1] has the largest sum 1.
Example 3:
Input: nums = [5,4,-1,7,8]
Output: 23
Explanation: The subarray [5,4,-1,7,8] has the largest sum 23.

Solution:

class Solution {
    public int maxSubArray(int[] nums) {
        int sum = 0;
        int max =Integer.MIN_VALUE;

        for(int i = 0;i<nums.length;i++){
            sum += nums[i];
            max = Math.max(sum,max);

            if(sum <0)
                sum = 0;
        }
        return max;
    }
}



75. Sort Colors

Medium


Companies:
 Microsoft ✯   Amazon ✯   VMware ✯   Adobe ✯   Salesforce ✯   Nvidia   	Grab   Uber   Facebook   Intel  

Hint
Given an array nums with n objects colored red, white, or blue, sort them in-place so that objects of the same color are adjacent, with the colors in the order red, white, and blue.
We will use the integers 0, 1, and 2 to represent the color red, white, and blue, respectively.
You must solve this problem without using the library's sort function.
 
Example 1:
Input: nums = [2,0,2,1,1,0]
Output: [0,0,1,1,2,2]
Example 2:
Input: nums = [2,0,1]
Output: [0,1,2]
 
Constraints:
* n == nums.length
* 1 <= n <= 300
* nums[i] is either 0, 1, or 2.

Solution:

class Solution {
    public void sortColors(int[] nums) {
        int len = nums.length;
        int cnt1 = 0,cnt2 = 0,cnt3 = 0;

        for(int i =0;i< nums.length;i++){
            if(nums[i] == 0)
                cnt1++;
            else if(nums[i] == 1)
                cnt2++;
            else if(nums[i] == 2)
                cnt3++;
            
        }

        for(int i = 0;i<cnt1;i++)
            nums[i] = 0;

        for(int i = cnt1;i<cnt1+cnt2;i++)
            nums[i] = 1;
        for(int i = cnt1+cnt2;i<len;i++)
            nums[i] = 2;
        
    }
}



121. Best Time to Buy and Sell Stock
Solved

Easy

Companies : 
 Amazon ✯   Facebook ✯   Microsoft ✯   Bloomberg ✯   Google ✯   Goldman Sachs   Adobe   Apple   Uber   Expedia   Oracle   Capital One   JPMorgan   Walmart Global Tech   ByteDance   Paypal   VMware   eBay   Cisco   Salesforce   Atlassian   ServiceNow   Visa   Docusign   Alation   tcs   tiktok   Zoho   Netflix   Zoom   GEICO  



You are given an array prices where prices[i] is the price of a given stock on the ith day.
You want to maximize your profit by choosing a single day to buy one stock and choosing a different day in the future to sell that stock.
Return the maximum profit you can achieve from this transaction. If you cannot achieve any profit, return 0.
 
Example 1:
Input: prices = [7,1,5,3,6,4]
Output: 5
Explanation: Buy on day 2 (price = 1) and sell on day 5 (price = 6), profit = 6-1 = 5.
Note that buying on day 2 and selling on day 1 is not allowed because you must buy before you sell.
Example 2:
Input: prices = [7,6,4,3,1]
Output: 0
Explanation: In this case, no transactions are done and the max profit = 0.


Solution:

class Solution {
    public int maxProfit(int[] prices) {

        int len = prices.length,min = prices[0],profit = 0;
        for(int i = 1;i<len;i++){
            
            int cost = prices[i] - min;
            profit= Math.max(cost,profit);
            min = Math.min(min,prices[i]);
            
        }
        return profit;
    }
}



48. Rotate Image

Medium

Companies:

 Cisco ✯   Facebook ✯   Microsoft ✯   Amazon ✯   Apple ✯   Adobe   				Google   Bloomberg   Rubrik   Uber  

You are given an n x n 2D matrix representing an image, rotate the image by 90 degrees (clockwise).
You have to rotate the image in-place, which means you have to modify the input 2D matrix directly. DO NOT allocate another 2D matrix and do the rotation.
 
Example 1:
￼
Input: matrix = [[1,2,3],[4,5,6],[7,8,9]]
Output: [[7,4,1],[8,5,2],[9,6,3]]
Example 2:
￼
Input: matrix = [[5,1,9,11],[2,4,8,10],[13,3,6,7],[15,14,12,16]]
Output: [[15,13,2,5],[14,3,4,1],[12,6,8,9],[16,7,10,11]]


Solution:

class Solution {
    public void rotate(int[][] matrix) {
        int rowL = matrix.length;
        int colL = matrix[0].length;

        for(int i = 0;i<rowL;i++){
            for(int j = i+1;j<colL;j++){
                int temp = matrix[i][j];
                matrix[i][j] = matrix[j][i];
                matrix[j][i] = temp;
            }
        }

        for(int i = 0;i<rowL;i++){
            for(int j = 0;j<colL/2;j++){
                int temp = matrix[i][j];
                matrix[i][j] = matrix[i][colL-1-j];
                matrix[i][colL-1-j] = temp;
            }
        }
        
    }
}



56. Merge Intervals

Medium

Topics

Companies:

 Facebook ✯   Amazon ✯   Google ✯   Bloomberg ✯   Salesforce ✯   Apple   Microsoft   Uber   Adobe   IBM   LinkedIn   Snapchat   Walmart Global Tech   VMware   Oracle   Yandex   Shopee   Twitter   Cisco   Intuit   Nvidia   Morgan Stanley   ByteDance   tiktok   GEICO  


Given an array of intervals where intervals[i] = [starti, endi], merge all overlapping intervals, and return an array of the non-overlapping intervals that cover all the intervals in the input.
 
Example 1:
Input: intervals = [[1,3],[2,6],[8,10],[15,18]]
Output: [[1,6],[8,10],[15,18]]
Explanation: Since intervals [1,3] and [2,6] overlap, merge them into [1,6].
Example 2:
Input: intervals = [[1,4],[4,5]]
Output: [[1,5]]
Explanation: Intervals [1,4] and [4,5] are considered overlapping.


Solution:

class Solution {
    public int[][] merge(int[][] intervals) {
        int len = intervals.length;
        List<int[]> ret = new ArrayList<>();

        if(len == 0) return ret.toArray(new int[0][]);

        Arrays.sort(intervals,(a,b)->{
            return a[0] - b[0];
        });

        int start = intervals[0][0];
        int end = intervals[0][1];

        for(int[] it : intervals){
            if(it[0] <= end){
                end = Math.max(end,it[1]);
            }
            else{
                ret.add(new int[]{start,end});
                start = it[0];
                end = it[1];
            }
        }
        ret.add(new int[]{start,end});
        return ret.toArray(new int[ret.size()][]);
    }
}


Companies:
Payu,Adobe

You are given an array arr of positive integers. Your task is to find all the leaders in the array. An element is considered a leader if it is greater than or equal to all elements to its right. The rightmost element is always a leader.
Examples:
Input: arr = [16, 17, 4, 3, 5, 2] 
Output: [17, 5, 2] 
Explanation: Note that there is nothing greater on the right side of 17, 5 and, 2.

Input: arr = [10, 4, 2, 4, 1]
 Output: [10, 4, 4, 1]
Explanation: Note that both of the 4s are in output, as to be a leader an equal element is also allowed on the right. side

Input: arr = [5, 10, 20, 40]
Output: [40]
Explanation: When an array is sorted in increasing order, only the rightmost element is leader.

Input: arr = [30, 10, 10, 5]
Output: [30, 10, 10, 5]
Explanation: When an array is sorted in non-increasing order, all elements are leaders.

Constraints: 1 <= arr.size() <= 106 0 <= arr[i] <= 106


Solutions:

class Solution {
    static ArrayList<Integer> leaders(int arr[]) {
        int len = arr.length;
        ArrayList<Integer> ans = new ArrayList<>();
        int max = arr[len-1];
        ans.add(max);
        for(int i = len-2;i>= 0;i--){
           if(arr[i] >= max){
               ans.add(arr[i]);
               max = arr[i];
            }
        }
        Collections.sort(ans,Collections.reverseOrder());
        return ans;
    }
}



Longest Consecutive Subsequence

Difficulty: Medium

Companies:
Amazon,Microsoft,Walmart

Given an array arr[] of non-negative integers. Find the length of the longest sub-sequence such that elements in the subsequence are consecutive integers, the consecutive numbers can be in any order.
Examples:
Input: arr[] = [2, 6, 1, 9, 4, 5, 3] 
Output: 6 
Explanation: The consecutive numbers here are 1, 2, 3, 4, 5, 6. These 6 numbers form the longest consecutive subsquence.

Input: arr[] = [1, 9, 3, 10, 4, 20, 2] 
Output: 4 
Explanation: 1, 2, 3, 4 is the longest consecutive subsequence.

Input: arr[] = [15, 13, 12, 14, 11, 10, 9] 
Output: 7 
Explanation: The longest consecutive subsequence is 9, 10, 11, 12, 13, 14, 15, which has a length of 7.

Constraints: 1 <= arr.size() <= 105 0 <= arr[i] <= 105
Try more examples


Solution:

class Solution {

    // Function to return length of longest subsequence of consecutive integers.
    public int findLongestConseqSubseq(int[] arr) {
        int len = arr.length;
        int min = Integer.MAX_VALUE;
        int longest = 1;
        
        Set<Integer> st = new HashSet<>();
        
        for(int i = 0;i<len;i++){
            st.add(arr[i]);
        }
        
        for(int val : arr){
            if(!st.contains(val-1)){
                int count = 1;
                int x = val;
                while(st.contains(x + 1)){
                    x = x +1;
                    count = count +1;
                }
                longest = Math.max(count,longest);
            }
        }
        
        return longest;
    }
}




15. 3Sum

Medium

Companies:
 Amazon ✯   Facebook ✯   Microsoft ✯   Apple ✯   Adobe ✯   Google   Walmart Global Tech   Bloomberg   Uber   Qualtrics   Yahoo   Goldman Sachs   tiktok   Salesforce   VMware   ByteDance   Morgan Stanley   Cisco   Oracle   Tesla   American Express   Infosys  

Hint
Given an integer array nums, return all the triplets [nums[i], nums[j], nums[k]] such that i != j, i != k, and j != k, and nums[i] + nums[j] + nums[k] == 0.
Notice that the solution set must not contain duplicate triplets.
 
Example 1:
Input: nums = [-1,0,1,2,-1,-4]
Output: [[-1,-1,2],[-1,0,1]]
Explanation: 
nums[0] + nums[1] + nums[2] = (-1) + 0 + 1 = 0.
nums[1] + nums[2] + nums[4] = 0 + 1 + (-1) = 0.
nums[0] + nums[3] + nums[4] = (-1) + 2 + (-1) = 0.
The distinct triplets are [-1,0,1] and [-1,-1,2].
Notice that the order of the output and the order of the triplets does not matter.
Example 2:
Input: nums = [0,1,1]
Output: []
Explanation: The only possible triplet does not sum up to 0.
Example 3:
Input: nums = [0,0,0]
Output: [[0,0,0]]
Explanation: The only possible triplet sums up to 0.
 
Constraints:
* 3 <= nums.length <= 3000
* -105 <= nums[i] <= 105


Solution:

class Solution {
    public List<List<Integer>> threeSum(int[] nums) {
        int len = nums.length;
        List<List<Integer>> ans = new ArrayList<>();
        Arrays.sort(nums);
        for(int i = 0;i<len;i++){
            
            if(i != 0 && nums[i] == nums[i-1])
                continue;

            int j = i+1,k = len-1;

            while(j < k){
                int sum = nums[i] + nums[j] + nums[k];
                if(sum < 0)
                    j++;
                else if(sum > 0)
                    k--;
                else{
                    List<Integer> temp = Arrays.asList(nums[i],nums[j],nums[k]);
                    ans.add(temp);
                    j++;
                    k--;
                    while(j < k && nums[j] == nums[j-1]) j++;
                    while(j < k && nums[k] == nums[k+1]) k--;
                }  
            }
        }
        return ans;
    }
}



18. 4Sum

Medium

Companies:
 Amazon ✯   Facebook ✯   Apple ✯   Microsoft ✯   Adobe ✯   Google   Yahoo   Infosys   LinkedIn  

Given an array nums of n integers, return an array of all the unique quadruplets [nums[a], nums[b], nums[c], nums[d]] such that:
* 0 <= a, b, c, d < n
* a, b, c, and d are distinct.
* nums[a] + nums[b] + nums[c] + nums[d] == target
You may return the answer in any order.
 
Example 1:
Input: nums = [1,0,-1,0,-2,2], target = 0
Output: [[-2,-1,1,2],[-2,0,0,2],[-1,0,0,1]]
Example 2:
Input: nums = [2,2,2,2,2], target = 8
Output: [[2,2,2,2]]
 
Constraints:
* 1 <= nums.length <= 200
* -109 <= nums[i] <= 109
* -109 <= target <= 109

Solution:

class Solution {
    public List<List<Integer>> fourSum(int[] nums, int target) {
        int len = nums.length;
        List<List<Integer>> ans = new ArrayList<>();
        Arrays.sort(nums);

        for(int i = 0;i<len-3;i++){    
            if(i != 0 && nums[i] == nums[i-1])
                continue;
            for(int j = i+1;j<len-2;j++){
                if(j > i+1 && nums[j] == nums[j-1])
                    continue;

                int k = j+1;
                int l = len-1;
                
                while(k<l){
                    long sum = (long)nums[i] + nums[j] + nums[k] + nums[l];
                    if(sum == target){
                        List<Integer> temp = Arrays.asList(nums[i],nums[j],nums[k],nums[l]);
                        ans.add(temp);
                        k++;
                        l--;
                        while(k<l && nums[k] == nums[k-1]) k++;
                        while(k<l && nums[l] == nums[l+1]) l--;
                    }
                    else if(sum < target)
                        k++;
                    else
                        l--; 
                }
            }
        }
        return ans;
    }
}



Largest subarray with 0 sum

Difficulty: Medium

Given an array arr containing both positive and negative integers, the task is to compute the length of the largest subarray that has a sum of 0.
Examples:
Input: arr[] = [15, -2, 2, -8, 1, 7, 10, 23] 
Output: 5 
Explanation: The largest subarray with a sum of 0 is [-2, 2, -8, 1, 7].

Input: arr[] = [2, 10, 4]
Output: 0
Explanation: There is no subarray with a sum of 0.

Input: arr[] = [1, 0, -4, 3, 1, 0] 
Output: 5 
Explanation: The subarray is [0, -4, 3, 1, 0].

Constraints: 1 ≤ arr.size() ≤ 106 −103 ≤ arr[i] ≤ 103, for each valid i
Try more examples

Company Tags
Amazon,Microsoft,MakeMyTrip

class Solution {
    int maxLen(int arr[]) {
        int len = arr.length;
        int max = 0,sum =0;
        HashMap<Integer,Integer> map = new HashMap<>();
        
        for(int i = 0;i<len;i++){
            sum += arr[i];
            if(sum == 0)
                max = i + 1;
            else{
                if(map.get(sum) != null){
                    max = Math.max(i - map.get(sum),max);
                }
                else{
                    map.put(sum,i);
                }
            }
        }
        return max;
    }
}


2965. Find Missing and Repeated Values

Easy

Companies: No data as of now

You are given a 0-indexed 2D integer matrix grid of size n * n with values in the range [1, n2]. Each integer appears exactly once except a which appears twice and b which is missing. The task is to find the repeating and missing numbers a and b.
Return a 0-indexed integer array ans of size 2 where ans[0] equals to a and ans[1] equals to b.
 
Example 1:
Input: grid = [[1,3],[2,2]]
Output: [2,4]
Explanation: Number 2 is repeated and number 4 is missing so the answer is [2,4].
Example 2:
Input: grid = [[9,1,7],[8,9,2],[3,4,6]]
Output: [9,5]
Explanation: Number 9 is repeated and number 5 is missing so the answer is [9,5].
 
Constraints:
* 2 <= n == grid.length == grid[i].length <= 50
* 1 <= grid[i][j] <= n * n
* For all x that 1 <= x <= n * n there is exactly one x that is not equal to any of the grid members.
* For all x that 1 <= x <= n * n there is exactly one x that is equal to exactly two of the grid members.
* For all x that 1 <= x <= n * n except two of them there is exatly one pair of i, j that 0 <= i, j <= n - 1 and grid[i][j] == x.


Solution:
class Solution {
    public int[] findMissingAndRepeatedValues(int[][] grid) {

        int totEle = grid.length*grid[0].length;
        int tot = totEle*(totEle+1) / 2;
        HashSet<Integer> vis = new HashSet<>();
        int missing= -1,repeated = 0,sum = 0;

        for(int[] row : grid){
            for(int ele : row){
                if(vis.contains(ele)){
                    repeated = ele;
                }
                else{
                    vis.add(ele);
                }
                sum += ele;
            }
        }
        missing = tot - (sum - repeated);
        return new int[] {repeated,missing};
        
    }
}


152. Maximum Product Subarray

Medium

Companies:
LinkedIn ✯   Amazon ✯   Microsoft ✯   Bloomberg ✯   Infosys ✯   Google   Adobe  

Given an integer array nums, find a 
subarray

 that has the largest product, and return the product.

The test cases are generated so that the answer will fit in a 32-bit integer.
 
Example 1:
Input: nums = [2,3,-2,4]
Output: 6
Explanation: [2,3] has the largest product 6.
Example 2:
Input: nums = [-2,0,-1]
Output: 0
Explanation: The result cannot be 2, because [-2,-1] is not a subarray.
 
Constraints:
* 1 <= nums.length <= 2 * 104
* -10 <= nums[i] <= 10
* The product of any subarray of nums is guaranteed to fit in a 32-bit integer.

Solution:

class Solution {
    public int maxProduct(int[] nums) {
        int len = nums.length;
        if(len == 1) return nums[0];
        int max = Integer.MIN_VALUE,prefix = 1,suffix = 1;
        for(int i = 0;i<len;i++){
            prefix = prefix * nums[i];
            suffix = suffix * nums[len-i-1];
            max = Math.max(max,Math.max(prefix,suffix)); 
            if(prefix == 0) prefix = 1;
            if(suffix == 0) suffix = 1;
        }
        return max;
    }
}


                                   BINARY SEARCH

704. Binary Search

Easy

Companies:
 Amazon ✯   Apple ✯   Google ✯   Microsoft ✯   Bloomberg ✯   Adobe   Facebook   Uber   Yahoo  

Given an array of integers nums which is sorted in ascending order, and an integer target, write a function to search target in nums. If target exists, then return its index. Otherwise, return -1.
You must write an algorithm with O(log n) runtime complexity.
 
Example 1:
Input: nums = [-1,0,3,5,9,12], target = 9
Output: 4
Explanation: 9 exists in nums and its index is 4
Example 2:
Input: nums = [-1,0,3,5,9,12], target = 2
Output: -1
Explanation: 2 does not exist in nums so return -1
 
Constraints:
* 1 <= nums.length <= 104
* -104 < nums[i], target < 104
* All the integers in nums are unique.
* nums is sorted in ascending order.


Solution:
class Solution {
    public int search(int[] nums, int target) {
        int len = nums.length;
        int low = 0,high = len-1;
        while(low <= high){
            int mid = (high + low) / 2;
            if(target == nums[mid])
                return mid;
            else if(target > nums[mid])
                low = mid +1;
            else
                high = mid -1;
        }

        return -1;
        
    }
}


Floor in a Sorted Array


Given a sorted array arr[] (with unique elements) and an integer k, find the index (0-based) of the largest element in arr[] that is less than or equal to k. This element is called the "floor" of k. If such an element does not exist, return -1.
Examples
Input: arr[] = [1, 2, 8, 10, 11, 12, 19], k = 0
Output: -1 
Explanation: No element less than 0 is found. So output is -1.
Input: arr[] = [1, 2, 8, 10, 11, 12, 19], k = 5 
Output: 1 
Explanation: Largest Number less than 5 is 2 , whose index is 1.
Input: arr[] = [1, 2, 8], k = 1 
Output: 0 
Explanation: Largest Number less than or equal to 1 is 1 , whose index is 0.
Constraints: 1 ≤ arr.size() ≤ 106 1 ≤ arr[i] ≤ 106 0 ≤ k ≤ arr[n-1]

Companies:
Amazon

Solution:  class Solution {
    static int findFloor(int[] arr, int k) {
        int len = arr.length;
        int low = 0,high = len -1;
        int ind = -1;
        while(low <= high){
            int mid = (high + low) / 2;
               
            if(arr[mid] <= k){
                low = mid +1;
                ind = mid;
            }
            else{
                high = mid-1;
            }          
        }
        return ind;
    }
}


Given an unsorted array arr[] of integers and an integer x, find the floor and ceiling of x in arr[].
Floor of x is the largest element which is smaller than or equal to x. Floor of x doesn’t exist if x is smaller than smallest element of arr[]. Ceil of x is the smallest element which is greater than or equal to x. Ceil of x doesn’t exist if x is greater than greatest element of arr[].
Return an array of integers denoting the [floor, ceil]. Return -1 for floor or ceiling if the floor or ceiling is not present.
Examples:
Input: x = 7 , arr[] = [5, 6, 8, 9, 6, 5, 5, 6] 
Output: 6, 8 
Explanation: Floor of 7 is 6 and ceil of 7 is 8.

Input: x = 10 , arr[] = [5, 6, 8, 8, 6, 5, 5, 6] 
Output: 8, -1 
Explanation: Floor of 10 is 8 but ceil of 10 is not possible.

Expected Time Complexity: O(n) Expected Auxiliary Space: O(1)
Constraints : 1 ≤ arr.size ≤ 105 1 ≤ arr[i], x ≤ 106

Companies:
Not asked yet

Solution:
class Solution {
    public int[] getFloorAndCeil(int x, int[] arr) {
        int len = arr.length;
        Arrays.sort(arr);
        int floor= -1,ceil = -1;
        int low = 0,high = len-1;
        while(low <= high){
            int mid = (high + low) /2;
            
                if(arr[mid] == x){
                    floor = arr[mid];
                    ceil = arr[mid];
                    break;
                }
                else if(arr[mid] < x){
                    floor = arr[mid];
                    low = mid + 1;
                }
                else{
                    ceil = arr[mid];
                    high = mid -1;
                }

        }
    
        return new int[] {floor,ceil};
    }
}



35. Search Insert Position


Companies:
 Amazon ✯   Apple ✯   Adobe ✯   Google ✯   Bloomberg ✯   Uber   Facebook   VMware   tiktok  

Given a sorted array of distinct integers and a target value, return the index if the target is found. If not, return the index where it would be if it were inserted in order.
You must write an algorithm with O(log n) runtime complexity.
 
Example 1:
Input: nums = [1,3,5,6], target = 5
Output: 2
Example 2:
Input: nums = [1,3,5,6], target = 2
Output: 1
Example 3:
Input: nums = [1,3,5,6], target = 7
Output: 4
 
Constraints:
* 1 <= nums.length <= 104
* -104 <= nums[i] <= 104
* nums contains distinct values sorted in ascending order.
* -104 <= target <= 104


Solution:
class Solution {
    public int searchInsert(int[] nums, int target) {
        int len = nums.length;
        int low = 0,high = len-1,least = len;
        while(low <= high){
            int mid = (low + high) / 2;
            if(nums[mid] >= target) {
                least = mid;
                high = mid-1;
            }
            else{
                low = mid+1;
            }
        }
        return least;
    }
}



34. Find First and Last Position of Element in Sorted Array

Medium

Companies:
 Amazon ✯   Bloomberg ✯   ByteDance ✯   Facebook ✯   Google ✯   Microsoft   Oracle   Uber   LinkedIn   Goldman Sachs   Adobe   Wipro   Amadeus Software   Ion Trading   Verifone   VMWare   Airtel   Qualys   Apptad Inc.  

Given an array of integers nums sorted in non-decreasing order, find the starting and ending position of a given target value.
If target is not found in the array, return [-1, -1].
You must write an algorithm with O(log n) runtime complexity.
 
Example 1:
Input: nums = [5,7,7,8,8,10], target = 8
Output: [3,4]
Example 2:
Input: nums = [5,7,7,8,8,10], target = 6
Output: [-1,-1]
Example 3:
Input: nums = [], target = 0
Output: [-1,-1]
 
Constraints:
* 0 <= nums.length <= 105
* -109 <= nums[i] <= 109
* nums is a non-decreasing array.
* -109 <= target <= 109

Solution:
class Solution {
    public int findFirstOcc(int[] nums,int target){
        int len = nums.length;
        int low = 0,high = len-1;
        int first  = -1;
        while(low <= high){
            int mid = (low + high) / 2;
            if(nums[mid]== target){
                first = mid;
                high = mid -1;
            }
            else if(nums[mid] < target){
                low = mid +1;
            }
            else
                high = mid -1;
            
        }
        return first;
    }

    public int findLastOcc(int[] nums,int target){
        int len = nums.length;
        int low = 0,high = len-1;
        int last  = -1;
        while(low <= high){
            int mid = (low + high) / 2;
            if(nums[mid]== target){
                last = mid;
                low = mid +1;
            }
            else if(nums[mid] < target){
                low = mid +1;
            }
            else
                high = mid -1;
            
        }
        return last;
    }

    public int[] searchRange(int[] nums, int target) {
        int first = findFirstOcc(nums,target);
        if(first == -1) return new int[]{-1,-1};     
        int second = findLastOcc(nums,target);

        return new int[]{first,second};
    }
} 




33. Search in Rotated Sorted Array

Medium

Companies:
 Amazon ✯   Paytm ✯   Flipkart ✯   Snapdeal ✯   DE Shaw ✯   FactSet   Hike   MakeMyTrip   Intuit   BankBazaar   Times Internet   Facebook   tcs   Disney+ Hotstar   Qualcomm   Siemens   Optum   PhonePe   OYO   Arcesium   ZS Associates   Paytm   Park+   Microsoft   Freecharge   Travclan   Spinny   NCR Corporation   JPMorgan   Proteum   Freshworks   Cognizant   PayPal   SAP Labs   LinkedIn   Expedia   American Express   Innovacer   Informatica   Grab   Curefit   Capgemini   Accenture   Cisco   ShareChat   Apple   Delhivery   Eaton   Kempston Global   Groupon   Redbus   Qualys   ION Trading   InMobi   Practo   Maersk   Bloomberg   Airtel   Rippling   MindTree   Samsung   Sigmoid   Prystin Care   EagleView India   HashedIn   Nagarro   Adobe   Interics Tech   Citicorp   Traveloka   Vimana Aerotech   Navi Technologies   Veridic Private Limited   ByteDance   Alibaba   Tencent   Twitch   Yahoo   Yandex   Zillow   Zulily   Walmart Global Tech   Oracle   tiktok   VMware   Google   Visa   ServiceNow   Expedia   Nvidia   Salesforce   Goldman Sachs   Morgan Stanley   Splunk  


There is an integer array nums sorted in ascending order (with distinct values).
Prior to being passed to your function, nums is possibly rotated at an unknown pivot index k (1 <= k < nums.length) such that the resulting array is [nums[k], nums[k+1], ..., nums[n-1], nums[0], nums[1], ..., nums[k-1]] (0-indexed). For example, [0,1,2,4,5,6,7] might be rotated at pivot index 3 and become [4,5,6,7,0,1,2].
Given the array nums after the possible rotation and an integer target, return the index of target if it is in nums, or -1 if it is not in nums.
You must write an algorithm with O(log n) runtime complexity.
 
Example 1:
Input: nums = [4,5,6,7,0,1,2], target = 0
Output: 4
Example 2:
Input: nums = [4,5,6,7,0,1,2], target = 3
Output: -1
Example 3:
Input: nums = [1], target = 0
Output: -1
 
Constraints:
* 1 <= nums.length <= 5000
* -104 <= nums[i] <= 104
* All values of nums are unique.
* nums is an ascending array that is possibly rotated.
* -104 <= target <= 104


Solution:
class Solution {
    public int search(int[] nums, int target) {
        int len = nums.length;
        int low = 0,high = len-1;
        while(low <= high){
            int mid = (high + low)/2;
            if(nums[mid] == target) return mid;

            if(nums[low] <= nums[mid]){
                if(target >= nums[low] && target <= nums[mid]){
                    high = mid -1;
                }
                else
                    low = mid +1;
            }
            else{

                if(target >= nums[mid] && target <= nums[high]){
                    low = mid +1;
                }
                else
                    high = mid -1;
            }
        }
        return -1;  
    }
}



81. Search in Rotated Sorted Array II

Medium

Companies:
 Amazon ✯   Apple ✯   LinkedIn ✯   Adobe ✯   Facebook ✯  

There is an integer array nums sorted in non-decreasing order (not necessarily with distinct values).
Before being passed to your function, nums is rotated at an unknown pivot index k (0 <= k < nums.length) such that the resulting array is [nums[k], nums[k+1], ..., nums[n-1], nums[0], nums[1], ..., nums[k-1]] (0-indexed). For example, [0,1,2,4,4,4,5,6,6,7] might be rotated at pivot index 5 and become [4,5,6,6,7,0,1,2,4,4].
Given the array nums after the rotation and an integer target, return true if target is in nums, or false if it is not in nums.
You must decrease the overall operation steps as much as possible.
 
Example 1:
Input: nums = [2,5,6,0,0,1,2], target = 0
Output: true
Example 2:
Input: nums = [2,5,6,0,0,1,2], target = 3
Output: false
 
Constraints:
* 1 <= nums.length <= 5000
* -104 <= nums[i] <= 104
* nums is guaranteed to be rotated at some pivot.
* -104 <= target <= 104

Solution:

class Solution {
    public boolean search(int[] nums, int target) {
        int len = nums.length;
        int low = 0,high = len-1;
        while(low <= high){
            int mid = (low + high)/2;
            if(nums[mid] == target) return true;

            if(nums[low] == nums[mid] && nums[mid] == nums[high]){
                low = low +1;
                high= high -1;
                continue;
            }

            if(nums[low] <= nums[mid]){
                if(target >= nums[low] && target <= nums[mid]){
                    high = mid -1;
                }
                else
                    low = mid +1;
            }
            else{
                if(target >= nums[mid] && target <= nums[high]){
                    low = mid +1;
                }
                else
                    high = mid -1;
            }
        }
        return false;   
    }
}


153. Find Minimum in Rotated Sorted Array

Medium

Companies:
Amazon ✯   Facebook ✯   Microsoft ✯   Adobe ✯   Goldman Sachs ✯   Uber   Oracle  

Hint
Suppose an array of length n sorted in ascending order is rotated between 1 and n times. For example, the array nums = [0,1,2,4,5,6,7] might become:
* [4,5,6,7,0,1,2] if it was rotated 4 times.
* [0,1,2,4,5,6,7] if it was rotated 7 times.
Notice that rotating an array [a[0], a[1], a[2], ..., a[n-1]] 1 time results in the array [a[n-1], a[0], a[1], a[2], ..., a[n-2]].
Given the sorted rotated array nums of unique elements, return the minimum element of this array.
You must write an algorithm that runs in O(log n) time.
 
Example 1:
Input: nums = [3,4,5,1,2]
Output: 1
Explanation: The original array was [1,2,3,4,5] rotated 3 times.
Example 2:
Input: nums = [4,5,6,7,0,1,2]
Output: 0
Explanation: The original array was [0,1,2,4,5,6,7] and it was rotated 4 times.
Example 3:
Input: nums = [11,13,15,17]
Output: 11
Explanation: The original array was [11,13,15,17] and it was rotated 4 times. 
 
Constraints:
* n == nums.length
* 1 <= n <= 5000
* -5000 <= nums[i] <= 5000
* All the integers of nums are unique.
* nums is sorted and rotated between 1 and n times.

Solution:

class Solution {
    public int findMin(int[] nums) {
        int len = nums.length;
        int low = 0,high = len-1,min = Integer.MAX_VALUE;

        while(low <= high){
            int mid = (low + high) /2;
            
            if(nums[low] <= nums[mid]){
                min = Math.min(nums[low],min);
                low = mid +1;
            }
            else{
                min = Math.min(nums[mid],min);
                high = mid-1;
            }
        }
        return min;    
    }
}



540. Single Element in a Sorted Array

Medium

Companies:
 Amazon ✯   Facebook ✯   Microsoft ✯   Google ✯   Apple ✯   Nvidia  

You are given a sorted array consisting of only integers where every element appears exactly twice, except for one element which appears exactly once.
Return the single element that appears only once.
Your solution must run in O(log n) time and O(1) space.
 
Example 1:
Input: nums = [1,1,2,3,3,4,4,8,8]
Output: 2
Example 2:
Input: nums = [3,3,7,7,10,11,11]
Output: 10
 
Constraints:
* 1 <= nums.length <= 105
* 0 <= nums[i] <= 105

Solution:

class Solution {
    public int singleNonDuplicate(int[] nums) {
        int len = nums.length;
        int low = 1,high = len-2;
        if(len == 1) return nums[0];
        if(nums[len-1] != nums[len-2]) return nums[len-1];
        if(nums[0] != nums[1]) return nums[0];

        while(low <= high){
            int mid = (low + high)/2;
            if(nums[mid] != nums[mid+1] && nums[mid] != nums[mid-1]) return nums[mid];

            if(mid % 2 == 0 && nums[mid] == nums[mid+1] || mid %2 == 1 && nums[mid] == nums[mid-1])
                low = mid+1;
            else
                high = mid-1;
        }
        return -1;
    }
}



Find Kth Rotation


Given an increasing sorted rotated array arr of distinct integers. The array is right-rotated k times. Find the value of k. Let's suppose we have an array arr = [2, 4, 6, 9], so if we rotate it by 2 times so that it will look like this: After 1st Rotation : [9, 2, 4, 6] After 2nd Rotation : [6, 9, 2, 4]

Examples:

Input: arr = [5, 1, 2, 3, 4] 
Output: 1 
Explanation: The given array is 5 1 2 3 4. The original sorted array is 1 2 3 4 5. We can see that the array was rotated 1 times to the right.

Input: arr = [1, 2, 3, 4, 5] 
Output: 0 
Explanation: The given array is not rotated.

Expected Time Complexity: O(log(n)) Expected Auxiliary Space: O(1)
Companies:
Flipkart,Amazon,ABCO

Solution:

class Solution {
    public int findKRotation(List<Integer> arr) {
        int len = arr.size();
        int low = 0,high = len-1,ind = -1,ans = Integer.MIN_VALUE;
        
        ans = Math.max(arr.get(low),arr.get(high));
        
        while(low <= high){
            int mid = (low + high)/2;
    
            if(arr.get(low) <= arr.get(mid)){
                if(arr.get(mid) < ans){
                    
                    ans = arr.get(low);
                }
                low = mid +1;
            }
            else{
                high = mid -1;
                if(arr.get(mid) < ans){
                    ans = arr.get(mid);
                }
                
            }
        }
        return arr.indexOf(ans);
    }
}



875. Koko Eating Bananas

Medium


Companies:
 Facebook ✯   Amazon ✯   Google ✯   Microsoft ✯   Airbnb ✯  

Koko loves to eat bananas. There are n piles of bananas, the ith pile has piles[i] bananas. The guards have gone and will come back in h hours.
Koko can decide her bananas-per-hour eating speed of k. Each hour, she chooses some pile of bananas and eats k bananas from that pile. If the pile has less than k bananas, she eats all of them instead and will not eat any more bananas during this hour.
Koko likes to eat slowly but still wants to finish eating all the bananas before the guards return.
Return the minimum integer k such that she can eat all the bananas within h hours.
 
Example 1:
Input: piles = [3,6,7,11], h = 8
Output: 4
Example 2:
Input: piles = [30,11,23,4,20], h = 5
Output: 30
Example 3:
Input: piles = [30,11,23,4,20], h = 6
Output: 23


class Solution {
    public int findMax(int[] arr){
        int max = Integer.MIN_VALUE;
        for(int i = 0;i<arr.length;i++){
            max = Math.max(max,arr[i]);
        }
        return max;

    }
    public int findMin(int[] arr,int hourly){
        int len = arr.length,total = 0;
        for(int i = 0;i<len;i++){
            total += Math.ceil((double)arr[i]/(double)hourly);
        }
        return total;

    }
    public int minEatingSpeed(int[] piles, int h) {
        int len = piles.length;
        int max = findMax(piles);
        int low = 1,high = max,ans = max;;
        while(low <= high){
            int mid = (low + high) /2;
            int min = findMin(piles,mid);
            if(min <= h){
                ans = min;
                high = mid-1;
            }
            else
                low = mid +1;
        }
        return low;
        
    }
}

1482. Minimum Number of Days to Make m Bouquets
Medium

Companies:
 Google ✯  

Hint
You are given an integer array bloomDay, an integer m and an integer k.
You want to make m bouquets. To make a bouquet, you need to use k adjacent flowers from the garden.
The garden consists of n flowers, the ith flower will bloom in the bloomDay[i] and then can be used in exactly one bouquet.
Return the minimum number of days you need to wait to be able to make m bouquets from the garden. If it is impossible to make m bouquets return -1.
 
Example 1:
Input: bloomDay = [1,10,3,10,2], m = 3, k = 1
Output: 3
Explanation: Let us see what happened in the first three days. x means flower bloomed and _ means flower did not bloom in the garden.
We need 3 bouquets each should contain 1 flower.
After day 1: [x, _, _, _, _]   // we can only make one bouquet.
After day 2: [x, _, _, _, x]   // we can only make two bouquets.
After day 3: [x, _, x, _, x]   // we can make 3 bouquets. The answer is 3.
Example 2:
Input: bloomDay = [1,10,3,10,2], m = 3, k = 2
Output: -1
Explanation: We need 3 bouquets each has 2 flowers, that means we need 6 flowers. We only have 5 flowers so it is impossible to get the needed bouquets and we return -1.
Example 3:
Input: bloomDay = [7,7,7,7,12,7,7], m = 2, k = 3
Output: 12
Explanation: We need 2 bouquets each should have 3 flowers.
Here is the garden after the 7 and 12 days:
After day 7: [x, x, x, x, _, x, x]
We can make one bouquet of the first three flowers that bloomed. We cannot make another bouquet from the last three flowers that bloomed because they are not adjacent.
After day 12: [x, x, x, x, x, x, x]
It is obvious that we can make two bouquets in different ways.


class Solution {
    public boolean isPossible(int[] bloomDay,int day,int noOfBo,int noOfFlo){
        int count = 0,noOfBoPos=0;
        for(int i = 0;i<bloomDay.length;i++){
            if(bloomDay[i] <= day){
                count++;
            }
            else{
                noOfBoPos += count/noOfFlo;
                count = 0;
            }            
        }
        noOfBoPos += count/noOfFlo;
        return noOfBoPos >= noOfBo;
    }
    public int minDays(int[] bloomDay, int m, int k) {
        long len = (long)bloomDay.length;
        long val = (long)m*k;
        if(val > len) return -1;

        int max = Integer.MIN_VALUE,min = Integer.MAX_VALUE;

        for(int day : bloomDay){
            min = Math.min(min,day);
            max = Math.max(max,day);
        }
        
        int low = min,high = max;

        while(low <= high){
            int mid = (low + high)/2;
            if(isPossible(bloomDay,mid,m,k)){
                high = mid-1;
            }
            else{
                low = mid +1;
            }
        }
        return low;        
    }
}


1283. Find the Smallest Divisor Given a Threshold

Medium

Companies
Salesforce ✯   Airbnb ✯  

Hint
Given an array of integers nums and an integer threshold, we will choose a positive integer divisor, divide all the array by it, and sum the division's result. Find the smallest divisor such that the result mentioned above is less than or equal to threshold.
Each result of the division is rounded to the nearest integer greater than or equal to that element. (For example: 7/3 = 3 and 10/2 = 5).
The test cases are generated so that there will be an answer.
 
Example 1:
Input: nums = [1,2,5,9], threshold = 6
Output: 5
Explanation: We can get a sum to 17 (1+2+5+9) if the divisor is 1. 
If the divisor is 4 we can get a sum of 7 (1+1+2+3) and if the divisor is 5 the sum will be 5 (1+1+1+2). 
Example 2:
Input: nums = [44,22,33,11,1], threshold = 5
Output: 44
 
Constraints:
* 1 <= nums.length <= 5 * 104
* 1 <= nums[i] <= 106
* nums.length <= threshold <= 106


class Solution {
    public boolean findDiv(int[] nums,int threshold,int div){
        int count = 0;
        for(int num : nums){
            count += Math.ceil((double)num/(double)div);
            if(count > threshold) return false;
        }
        return count <= threshold;

    }
    public int smallestDivisor(int[] nums, int threshold) {
        int len = nums.length;
        int max = Integer.MIN_VALUE;
        for(int num : nums){
            max = Math.max(max,num);
        }
        int low = 1,high = max;
        while(low <= high){
            int mid = (low + high)/2;
            if(findDiv(nums,threshold,mid)){
                high = mid-1;
            }else{
                low = mid+1;
            }
        }
        return low;     
    }
}  1011. Capacity To Ship Packages Within D Days

Medium


Companies:
 Facebook ✯   TikTok ✯   Flipkart ✯   Expedia ✯   Amazon ✯   Bloomberg   Oracle   Goldman Sachs   Salesforce   Agoda   Google   Apple   Uber   Adobe   Microsoft   DoorDash   CureFit  


Hint
A conveyor belt has packages that must be shipped from one port to another within days days.
The ith package on the conveyor belt has a weight of weights[i]. Each day, we load the ship with packages on the conveyor belt (in the order given by weights). We may not load more weight than the maximum weight capacity of the ship.
Return the least weight capacity of the ship that will result in all the packages on the conveyor belt being shipped within days days.
 
Example 1:
Input: weights = [1,2,3,4,5,6,7,8,9,10], days = 5
Output: 15
Explanation: A ship capacity of 15 is the minimum to ship all the packages in 5 days like this:
1st day: 1, 2, 3, 4, 5
2nd day: 6, 7
3rd day: 8
4th day: 9
5th day: 10

Note that the cargo must be shipped in the order given, so using a ship of capacity 14 and splitting the packages into parts like (2, 3, 4, 5), (1, 6, 7), (8), (9), (10) is not allowed.
Example 2:
Input: weights = [3,2,2,4,1,4], days = 3
Output: 6
Explanation: A ship capacity of 6 is the minimum to ship all the packages in 3 days like this:
1st day: 3, 2
2nd day: 2, 4
3rd day: 1, 4
Example 3:
Input: weights = [1,2,3,1,1], days = 4
Output: 3
Explanation:
1st day: 1
2nd day: 2
3rd day: 3
4th day: 1, 1
 
Constraints:
* 1 <= days <= weights.length <= 5 * 104
* 1 <= weights[i] <= 500


class Solution {
    public boolean findDays(int[] weights,int cap,int max){
        int load = 0,day = 1;
        for(int weight : weights){
            load += weight;
            if(load > cap){
                day += 1;
                if(day > max) return false;
                load = weight;
            }
        }
        return true;
    }

    public int shipWithinDays(int[] weights, int days) {
        int len = weights.length;
        int low = Integer.MIN_VALUE,high = 0;
        for(int weight : weights){
            low = Math.max(low,weight);
            high += weight;
        }
        while(low <= high){
            int mid = (low + high)/2;
            if(findDays(weights,mid,days)){
                high = mid-1;
            }
            else{
                low = mid+1;
            }
        }
        return low;
        
    }
}


1539. Kth Missing Positive Number

Easy

Topics

Companies:
 Facebook ✯   tiktok ✯   Microsoft ✯   Google ✯   Amazon ✯  

Hint
Given an array arr of positive integers sorted in a strictly increasing order, and an integer k.
Return the kth positive integer that is missing from this array.
 
Example 1:
Input: arr = [2,3,4,7,11], k = 5
Output: 9
Explanation: The missing positive integers are [1,5,6,8,9,10,12,13,...]. The 5th missing positive integer is 9.
Example 2:
Input: arr = [1,2,3,4], k = 2
Output: 6
Explanation: The missing positive integers are [5,6,7,...]. The 2nd missing positive integer is 6.
 
Constraints:
* 1 <= arr.length <= 1000
* 1 <= arr[i] <= 1000
* 1 <= k <= 1000
* arr[i] < arr[j] for 1 <= i < j <= arr.length
 
Follow up:
Could you solve this problem in less than O(n) complexity?

Solution:

class Solution {
    public int findKthPositive(int[] arr, int k) {
        int len = arr.length;
        int low = 0,high = len-1;

        if(len == 1 && k<arr[0]) return arr[0]-k;

        while(low <= high){
            int mid = (low + high)/2;
            int missing = arr[mid] - (mid + 1);
            if(missing < k){
                low = mid +1;
            }
            else
                high = mid-1;
            
        }
        return low+k;

        
    }
}




You are given an array with unique elements of stalls[], which denote the position of a stall. You are also given an integer k which denotes the number of aggressive cows. Your task is to assign stalls to k cows such that the minimum distance between any two of them is the maximum possible.
Examples :
Input: stalls[] = [1, 2, 4, 8, 9], k = 3 
Output: 3 
Explanation: The first cow can be placed at stalls[0], 
the second cow can be placed at stalls[2] and the third cow can be placed at stalls[3]. The minimum distance between cows, in this case, is 3, which also is the largest among all possible ways.

Input: stalls[] = [10, 1, 2, 7, 5], k = 3 
Output: 4 
Explanation: The first cow can be placed at stalls[0], the second cow can be placed at stalls[1] and the third cow can be placed at stalls[4]. The minimum distance between cows, in this case, is 4, which also is the largest among all possible ways.

Input: stalls[] = [2, 12, 11, 3, 26, 7], k = 5 
Output: 1 
Explanation: Each cow can be placed in any of the stalls, as the no. of stalls are exactly equal to the number of cows. The minimum distance between cows, in this case, is 1, which also is the largest among all possible ways.

Constraints: 2 <= stalls.size() <= 106 0 <= stalls[i] <= 108 1 <= k <= stalls.size()

Solution:

class Solution {
    public static boolean isPossible(int[] arr,int dist,int maxCows){
        Arrays.sort(arr);
        int least = arr[0],cows = 1;
        for(int i = 1;i<arr.length;i++){
            if(arr[i] - least >= dist){
                cows++;
                least = arr[i];
            }
            if(cows >= maxCows) return true;
        }
        return false;
    }
    public static int aggressiveCows(int[] stalls, int k) {
        int len = stalls.length;
        int max = Integer.MIN_VALUE;
        for(int stall : stalls){
            max = Math.max(max,stall);
        }
        int low = 1,high = max;
        
        while(low <= high){
            int mid = (low + high)/2;
            if(isPossible(stalls,mid,k)){
                low = mid + 1;
            }
            else{
                high = mid -1;
            }
        }
        return high;
       
    }
}

410. Split Array Largest Sum
Hard

Topics

Companies:
Google ✯   Amazon ✯   tiktok ✯   Facebook ✯   ByteDance ✯   Apple  

Given an integer array nums and an integer k, split nums into k non-empty subarrays such that the largest sum of any subarray is minimized.
Return the minimized largest sum of the split.
A subarray is a contiguous part of the array.
 
Example 1:
Input: nums = [7,2,5,10,8], k = 2
Output: 18
Explanation: There are four ways to split nums into two subarrays.
The best way is to split it into [7,2,5] and [10,8], where the largest sum among the two subarrays is only 18.
Example 2:
Input: nums = [1,2,3,4,5], k = 2
Output: 9
Explanation: There are four ways to split nums into two subarrays.
The best way is to split it into [1,2,3] and [4,5], where the largest sum among the two subarrays is only 9.
 
Constraints:
* 1 <= nums.length <= 1000
* 0 <= nums[i] <= 106
* 1 <= k <= min(50, nums.length)


Solution:
class Solution {
    public int countPossible(int[] arr,int mid){
        int least = arr[0],count = 1;
        for(int i = 1;i<arr.length;i++){
            if(least + arr[i] <= mid){
                least += arr[i];
            }
            else{
                count++;
                least = arr[i];
            }
        }
        return count;

    }
    public int splitArray(int[] nums, int k) {
        int len = nums.length,max = Integer.MIN_VALUE;
        int high = 0;
        for(int  num : nums){
            max  = Math.max(max,num);
            high += num;
        }
        int low = max;
        while(low <= high){
            int mid = (low + high)/2;
            if(countPossible(nums,mid) > k){
                low = mid+1;
            }
            else
                high = mid -1;
        }
        return low; 
        
    }
}


4. Median of Two Sorted Arrays
Hard

Topics

Companies:
 Amazon ✯   Samsung ✯   ByteDance ✯   Wish ✯   Grab ✯   Optum   Atlassian   Wells Fargo   Adobe   IBM   Tata   Intuit   Paypal   Coding Ninjas   BYJUS   Meddo Health   Nagarro   Hyper Verge   Paytm   Congnizant   AlphaSense Inc.   Accolite   Hashedin   Kempston   Amdocs   LTI - Larsen & Toubro Infotech   JP Morgan Chase   Tokopedia   Goldman Sachs   Microsoft   Apple   Google   Facebook   ServiceNow   Paypal   Bloomberg   VMware   LinkedIn   Walmart Global Tech   Yandex  


Given two sorted arrays nums1 and nums2 of size m and n respectively, return the median of the two sorted arrays.
The overall run time complexity should be O(log (m+n)).
 
Example 1:
Input: nums1 = [1,3], nums2 = [2]
Output: 2.00000
Explanation: merged array = [1,2,3] and median is 2.
Example 2:
Input: nums1 = [1,2], nums2 = [3,4]
Output: 2.50000
Explanation: merged array = [1,2,3,4] and median is (2 + 3) / 2 = 2.5.
 
Constraints:
* nums1.length == m
* nums2.length == n
* 0 <= m <= 1000
* 0 <= n <= 1000
* 1 <= m + n <= 2000
* -106 <= nums1[i], nums2[i] <= 106


Solution:
class Solution {
    public double findMedianSortedArrays(int[] nums1, int[] nums2) {
        int len1 = nums1.length,len2 = nums2.length;
        if(len1 > len2) return findMedianSortedArrays(nums2,nums1);
        int low = 0,high = len1;
        int left = (len1+len2+1)/2;
        while(low <= high){
            int mid1 = (low + high)/2;
            int mid2 = left-mid1;
            int l1 = Integer.MIN_VALUE,l2 = Integer.MIN_VALUE;
            int r1 = Integer.MAX_VALUE,r2 = Integer.MAX_VALUE;
            if(mid1<len1) r1 = nums1[mid1];
            if(mid2<len2) r2 = nums2[mid2];
            if(mid1-1 >= 0) l1 = nums1[mid1-1];
            if(mid2-1 >= 0) l2 = nums2[mid2-1];

            if(l1 <= r2 && l2 <= r1){
                if((len1+len2) %2 == 1) return Math.max(l1,l2);
                else return (double)((Math.max(l1,l2)+Math.min(r1,r2))/2.0);

            }
            else if(l1 > r2)
                high = mid1 -1;
            else
                low = mid1 +1;

        }

        return 0;
    }
}   K-th element of two Arrays
Difficulty: Medium

Given two sorted arrays a[] and b[] and an element k, the task is to find the element that would be at the kth position of the combined sorted array.
Examples :
Input: a[] = [2, 3, 6, 7, 9], b[] = [1, 4, 8, 10], k = 5 
Output: 6 
Explanation: The final combined sorted array would be [1, 2, 3, 4, 6, 7, 8, 9, 10]. The 5th element of this array is 6.

Input: a[] = [100, 112, 256, 349, 770], b[] = [72, 86, 113, 119, 265, 445, 892], k = 7 
Output: 256 
Explanation: Combined sorted array is [72, 86, 100, 112, 113, 119, 256, 265, 349, 445, 770, 892]. The 7th element of this array is 256.

Constraints:
* 1 <= a.size(), b.size() <= 106
* 1 <= k <= a.size() + b.size()
* 0 <= a[i], b[i] < 108
Try more examples

Company Tags

FlipkartMicrosoft
Solution:

class Solution {
    public int kthElement(int a[], int b[], int k) {
       int len1 = a.length,len2 = b.length;
       if(len1 > len2) return kthElement(b,a,k);
       
       int low = Math.max(0,k-len2),high = Math.min(k,len1);
       while(low <= high){
           int mid1 = (low + high)/2;
           int mid2 = k-mid1;
           int l1 = Integer.MIN_VALUE,l2 = Integer.MIN_VALUE;
           int r1 = Integer.MAX_VALUE,r2 = Integer.MAX_VALUE;
           
           if(mid1 < len1) r1 = a[mid1];
           if(mid2 < len2) r2 = b[mid2];
           
           if(mid1-1 >= 0) l1 = a[mid1-1];
           if(mid2-1 >= 0) l2 = b[mid2-1];
           
           if(l1<=r2 && l2 <= r1){
               return Math.max(l1,l2);
           }
           else if(l1 > l2) high = mid1 -1;
           else low = mid1 +1;
           
       }
       return 0;
    }
}




74. Search a 2D Matrix

Medium

Topics

Companies:
 Facebook ✯   Uber ✯   Accenture ✯   Cisco ✯   Publicis Sapient ✯   HSBC   Novus Platform   Gainsight   Accolite   Xperi   Quest Tech   Amazon   Codenation   Samsung   PhonePe   Wipro   Microsoft   Bloomberg   Apple   Adobe   Goldman Sachs   Oracle   Nvidia   Salesforce  

You are given an m x n integer matrix matrix with the following two properties:
* Each row is sorted in non-decreasing order.
* The first integer of each row is greater than the last integer of the previous row.
Given an integer target, return true if target is in matrix or false otherwise.
You must write a solution in O(log(m * n)) time complexity.
 
Example 1:
￼
Input: matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]], target = 3
Output: true
Example 2:
￼
Input: matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]], target = 13
Output: false
 
Constraints:
* m == matrix.length
* n == matrix[i].length
* 1 <= m, n <= 100
* -104 <= matrix[i][j], target <= 104 
Solution:

class Solution {
    public boolean searchMatrix(int[][] matrix, int target) {
        int n = matrix.length;
        int m = matrix[0].length;
        int high = n * m-1;
        int low = 0;
        while(low <= high){
            int mid = (low + high) /2;
            int row = mid / m;
            int col = mid % m;
            if(matrix[row][col] == target) return true;
            else if(matrix[row][col] > target) high = mid-1;
            else low = mid +1;
        }
        return false;
    }
}



240. Search a 2D Matrix II
Solved

Medium

Topics

Companies
Write an efficient algorithm that searches for a value target in an m x n integer matrix matrix. This matrix has the following properties:
* Integers in each row are sorted in ascending from left to right.
* Integers in each column are sorted in ascending from top to bottom.
 
Example 1:
￼
Input: matrix = [[1,4,7,11,15],[2,5,8,12,19],[3,6,9,16,22],[10,13,14,17,24],[18,21,23,26,30]], target = 5
Output: true
Example 2:
￼
Input: matrix = [[1,4,7,11,15],[2,5,8,12,19],[3,6,9,16,22],[10,13,14,17,24],[18,21,23,26,30]], target = 20
Output: false
 
Constraints:
* m == matrix.length
* n == matrix[i].length
* 1 <= n, m <= 300
* -109 <= matrix[i][j] <= 109
* All the integers in each row are sorted in ascending order.
* All the integers in each column are sorted in ascending order.
* -109 <= target <= 109

Solution:

class Solution {
    public boolean searchMatrix(int[][] matrix, int target) {
        int len1 = matrix.length;
        int len2 = matrix[0].length;
        int row = 0,col = len2-1;
        while(row<len1 && col >=0){
            if(matrix[row][col] == target)
                return true;
            else if(matrix[row][col] > target)
                col--;
            else
                row++;

        }
        return false;  
    }
}


1901. Find a Peak Element II

Medium

Companies:
Tiktok ✯   Facebook ✯   Google ✯   Amazon ✯   Xing ✯  

Hint
A peak element in a 2D grid is an element that is strictly greater than all of its adjacent neighbors to the left, right, top, and bottom.
Given a 0-indexed m x n matrix mat where no two adjacent cells are equal, find any peak element mat[i][j] and return the length 2 array [i,j].
You may assume that the entire matrix is surrounded by an outer perimeter with the value -1 in each cell.
You must write an algorithm that runs in O(m log(n)) or O(n log(m)) time.
 
Example 1:
￼
Input: mat = [[1,4],[3,2]]
Output: [0,1]
Explanation: Both 3 and 4 are peak elements so [1,0] and [0,1] are both acceptable answers.
Example 2:
￼
Input: mat = [[10,20,15],[21,30,14],[7,16,32]]
Output: [1,1]
Explanation: Both 30 and 32 are peak elements so [1,1] and [2,2] are both acceptable answers.
 
Constraints:
* m == mat.length
* n == mat[i].length
* 1 <= m, n <= 500
* 1 <= mat[i][j] <= 105
* No two adjacent cells are equal.  
Solution:
class Solution {
    public int findMaxEle(int mid,int[][] mat){
        int max = -1,ind = -1;
        for(int i = 0;i<mat.length;i++){
            if(mat[i][mid] > max){
                max = mat[i][mid];
                ind = i;
            }
        }
        return ind;
    }
    public int[] findPeakGrid(int[][] mat) {
        int len = mat.length;
        int cLen  = mat[0].length;

        int low = 0,high = cLen-1;
        while(low <= high){
            int mid = (low + high)/2;
            int ind = findMaxEle(mid,mat);
            int left = mid -1 >=0 ? mat[ind][mid-1]: -1;
            int right = mid+1 < cLen? mat[ind][mid+1]: -1;
            if(mat[ind][mid] > left && mat[ind][mid] > right){
                return new int[]{ind,mid};
            }
            else if(mat[ind][mid] < left) high = mid -1;
            else low = mid +1;
        }
        return new int[] {-1,-1};
        
    }
}
                                                                 ##SLIDING WINDOW AND TWO POINTERS
3. Longest Substring Without Repeating Characters

Medium

Companies:
 Amazon ✯   Microsoft ✯   Facebook ✯   Bloomberg ✯   Apple ✯   Google   Spotify   Adobe   Uber   VMware   Yahoo   Goldman Sachs   Oracle   Walmart Global Tech   Salesforce   Paypal   Samsung   Intuit   Yandex   Zoho   JPMorgan  

Example 1:
Input: s = "abcabcbb"
Output: 3
Explanation: The answer is "abc", with the length of 3.
Example 2:
Input: s = "bbbbb"
Output: 1
Explanation: The answer is "b", with the length of 1.
Example 3:
Input: s = "pwwkew"
Output: 3
Explanation: The answer is "wke", with the length of 3.
Notice that the answer must be a substring, "pwke" is a subsequence and not a substring.
 
Constraints:
* 0 <= s.length <= 5 * 104
* s consists of English letters, digits, symbols and spaces.


Solution:
class Solution {
    public int lengthOfLongestSubstring(String s) {
        int len = s.length();
        int left = 0,right = 0;
        int[] hash = new int[256];
        int maxLen = 0;
        Arrays.fill(hash,-1);

        while(right < len){
            if(hash[s.charAt(right)] != -1){
                if(hash[s.charAt(right)]>=left){
                    left = hash[s.charAt(right)]+1;;
                }
            }
            hash[s.charAt(right)] = right;
            maxLen = Math.max(maxLen,right-left+1);
            right++;
        }
        return maxLen;
        
    }
}

1004. Max Consecutive Ones III

Medium

Companies:
 Facebook ✯   Microsoft ✯   Google ✯   Amazon ✯   ByteDance ✯   Apple   Bloomberg  

Hint
Given a binary array nums and an integer k, return the maximum number of consecutive 1's in the array if you can flip at most k 0's.
 
Example 1:
Input: nums = [1,1,1,0,0,0,1,1,1,1,0], k = 2
Output: 6
Explanation: [1,1,1,0,0,1,1,1,1,1,1]
Bolded numbers were flipped from 0 to 1. The longest subarray is underlined.
Example 2:
Input: nums = [0,0,1,1,0,0,1,1,1,0,1,1,0,0,0,1,1,1,1], k = 3
Output: 10
Explanation: [0,0,1,1,1,1,1,1,1,1,1,1,0,0,0,1,1,1,1]
Bolded numbers were flipped from 0 to 1. The longest subarray is underlined.
 
Constraints:
* 1 <= nums.length <= 105
* nums[i] is either 0 or 1.
* 0 <= k <= nums.length

Solution:
class Solution {
    public int longestOnes(int[] nums, int k) {
      int len = nums.length;
      int left = 0,right = 0,maxLen = 0,zeros = 0;
      while(right < len){
        if(nums[right] == 0)
            zeros++;
        if(zeros > k){
            if(nums[left] == 0)
                zeros--;
            left++;
        }
        if(zeros <= k){
            maxLen = Math.max(maxLen,right-left+1);
        }
        right++;
      }   
      return maxLen;      
    }
}
 
424. Longest Repeating Character Replacement

Medium

Topics

Companies:
 Google ✯   Amazon ✯   Uber ✯   Adobe ✯  

You are given a string s and an integer k. You can choose any character of the string and change it to any other uppercase English character. You can perform this operation at most k times.
Return the length of the longest substring containing the same letter you can get after performing the above operations.
 
Example 1:
Input: s = "ABAB", k = 2
Output: 4
Explanation: Replace the two 'A's with two 'B's or vice versa.
Example 2:
Input: s = "AABABBA", k = 1
Output: 4
Explanation: Replace the one 'A' in the middle with 'B' and form "AABBBBA".
The substring "BBBB" has the longest repeating letters, which is 4.
There may exists other ways to achieve this answer too.
 
Constraints:
* 1 <= s.length <= 105
* s consists of only uppercase English letters.
* 0 <= k <= s.length

Solution:
class Solution {
    public int characterReplacement(String s, int k) {
        int len = s.length();
        int[] hash = new int[26];
        int left = 0,right = 0,maxLen = 0,maxFreq = 0;
        while(right < len){
            hash[s.charAt(right)-'A']++;
            maxFreq = Math.max(maxFreq,hash[s.charAt(right)-'A']);

            if((right-left+1)-maxFreq > k){
                hash[s.charAt(left)-'A']--;
                left++;
            }
            
            if((right-left + 1)-maxFreq <= k){
                maxLen = Math.max(maxLen,(right-left+1));
            }
            right++;
        }
        return maxLen;
    }
}

930. Binary Subarrays With Sum

Medium

Topics

Companies:
 Amazon ✯   Google ✯   Apple ✯   Uber ✯   C3 IoT ✯  

Given a binary array nums and an integer goal, return the number of non-empty subarrays with a sum goal.
A subarray is a contiguous part of the array.
 
Example 1:
Input: nums = [1,0,1,0,1], goal = 2
Output: 4
Explanation: The 4 subarrays are bolded and underlined below:
[1,0,1,0,1]
[1,0,1,0,1]
[1,0,1,0,1]
[1,0,1,0,1]
Example 2:
Input: nums = [0,0,0,0,0], goal = 0
Output: 15
 
Constraints:
* 1 <= nums.length <= 3 * 104
* nums[i] is either 0 or 1.
* 0 <= goal <= nums.length

Solution:
class Solution {
    public int countSubArrays(int[] nums,int goal){
        if(goal < 0) return 0;
        int len = nums.length,sum = 0;
        int l = 0,r = 0,count = 0;

        while(r < len){
            sum+= nums[r];
            while(sum > goal){
                sum = sum - nums[l];
                l++;
            }
            count = count + (r-l+1);
            r++;
        }
        return count;
    }
    public int numSubarraysWithSum(int[] nums, int goal) {

        return countSubArrays(nums,goal)-countSubArrays(nums,goal-1);

    }
}

1248. Count Number of Nice Subarrays

Medium

Topics

Companies:
 Amazon ✯   Adobe ✯   Robolox ✯   Booking.Com ✯ 
 
Hint
Given an array of integers nums and an integer k. A continuous subarray is called nice if there are k odd numbers on it.
Return the number of nice sub-arrays.
 
Example 1:
Input: nums = [1,1,2,1,1], k = 3
Output: 2
Explanation: The only sub-arrays with 3 odd numbers are [1,1,2,1] and [1,2,1,1].
Example 2:
Input: nums = [2,4,6], k = 1
Output: 0
Explanation: There are no odd numbers in the array.
Example 3:
Input: nums = [2,2,2,1,2,2,1,2,2,2], k = 2
Output: 16

Solution:
class Solution {
    public int countSubArray(int[] nums,int k){
        int r = 0,l = 0,sum = 0,count = 0;
        while(r < nums.length){
            sum += nums[r]%2;
            while(sum > k){
                sum = sum - nums[l]%2;
                l++;
            }
            count  = count + (r-l+1);
            r++;   
        }
        return count;
    }
    public int numberOfSubarrays(int[] nums, int k) {

        return countSubArray(nums,k)-countSubArray(nums,k-1);
    }
}

1358. Number of Substrings Containing All Three Characters

Medium

Topics

Companies:
 Microsoft ✯   Adobe ✯   DE Shaw ✯  

Hint
Given a string s consisting only of characters a, b and c.
Return the number of substrings containing at least one occurrence of all these characters a, b and c.
 
Example 1:
Input: s = "abcabc"
Output: 10
Explanation: The substrings containing at least one occurrence of the characters a, b and c are "abc", "abca", "abcab", "abcabc", "bca", "bcab", "bcabc", "cab", "cabc" and "abc" (again). 
Example 2:
Input: s = "aaacb"
Output: 3
Explanation: The substrings containing at least one occurrence of the characters a, b and c are "aaacb", "aacb" and "acb". 
Example 3:
Input: s = "abc"
Output: 1
 
Constraints:
* 3 <= s.length <= 5 x 10^4
* s only consists of a, b or c characters.

Solution:

class Solution {
    public int findMin(int[] lastSeen){
        int min = Integer.MAX_VALUE;
        for(int lstSeen : lastSeen){
            min = Math.min(lstSeen,min);
        }
        return min;

    }
    public int numberOfSubstrings(String s) {
        int len = s.length();
        int[] lastSeen = new int[3];
        int count = 0;
        Arrays.fill(lastSeen,-1);

        for(int i = 0;i<len;i++){
            lastSeen[s.charAt(i)-'a'] = i;
            if(lastSeen[0] != -1 && lastSeen[1] != -1 && lastSeen[2] != -1){
                count = count + (1+findMin(lastSeen));
            }
        }
        return count;
    }
}

1423. Maximum Points You Can Obtain from Cards

Medium

Topics

Companies:
 Google ✯   Amazon ✯   Adobe ✯  

Hint
There are several cards arranged in a row, and each card has an associated number of points. The points are given in the integer array cardPoints.
In one step, you can take one card from the beginning or from the end of the row. You have to take exactly k cards.
Your score is the sum of the points of the cards you have taken.
Given the integer array cardPoints and the integer k, return the maximum score you can obtain.
 
Example 1:
Input: cardPoints = [1,2,3,4,5,6,1], k = 3
Output: 12
Explanation: After the first step, your score will always be 1. However, choosing the rightmost card first will maximize your total score. The optimal strategy is to take the three cards on the right, giving a final score of 1 + 6 + 5 = 12.
Example 2:
Input: cardPoints = [2,2,2], k = 2
Output: 4
Explanation: Regardless of which two cards you take, your score will always be 4.
Example 3:
Input: cardPoints = [9,7,7,9,7,7,9], k = 7
Output: 55
Explanation: You have to take all the cards. Your score is the sum of points of all cards.
 
Constraints:
* 1 <= cardPoints.length <= 105
* 1 <= cardPoints[i] <= 104
* 1 <= k <= cardPoints.length 
Solution:
class Solution {
    public int maxScore(int[] cardPoints, int k) {
        int len = cardPoints.length;
        int left = 0,right= len-1,maxPoints = 0;
        int leftSum = 0,rightSum = 0;

        for(int i = 0;i<k;i++){
            leftSum += cardPoints[i];
        }
        maxPoints = leftSum;

        for(int i = k-1;i>=0;i--){
            leftSum = leftSum - cardPoints[i];
            rightSum = rightSum + cardPoints[right];
            right--;
            maxPoints = Math.max(maxPoints,leftSum+rightSum);
        }
        return maxPoints;        
    }
}


Longest Substring with K Uniques

Difficulty: Medium
Companies:
Amazon,Google,SAP Labs

Given a string s, you need to print the size of the longest possible substring with exactly k unique characters. If no possible substring exists, print -1.

Examples:
Input: s = "aabacbebebe", k = 3 Output: 7 
Explanation: "cbebebe" is the longest substring with 3 distinct characters.

Input: s = "aaaa", k = 2 Output: -1 
Explanation: There's no substring with 2 distinct characters.

Input: s = "aabaaab", k = 2 Output: 7 
Explanation: "aabaaab" is the longest substring with 2 distinct characters.

Constraints: 1 ≤ s.size() ≤ 105 1 ≤ k ≤ 26 All characters are lowercase letters

SolutIon:

class Solution {
    public int longestkSubstr(String s, int k) {
        int len = s.length();
        int left = 0,right = 0,maxLen = -1;
        HashMap<Character,Integer> mp = new HashMap<>();
        
        while(right < len){
            
            char ch = s.charAt(right);
            mp.put(ch,mp.getOrDefault(ch,0)+1);
            
            
            if(mp.size() > k){
                char leftChr = s.charAt(left);
                mp.put(leftChr,mp.get(leftChr)-1);
                if(mp.get(leftChr) == 0)
                    mp.remove(leftChr);
                left++;
            }
            
            if(mp.size() == k){
                maxLen = Math.max(maxLen,(right-left+1));
            }
            
            right++;
        }
        return maxLen;
    }
}


992. Subarrays with K Different Integers

Hard

Topics

Companies:
 TikTok ✯   Oracle ✯   Amazon ✯   Adobe ✯   Uber ✯   Expedia   Apple   Facebook   Google   Airbnb   DE Shaw  

Hint
Given an integer array nums and an integer k, return the number of good subarrays of nums.
A good array is an array where the number of different integers in that array is exactly k.
* For example, [1,2,3,1,2] has 3 different integers: 1, 2, and 3.
A subarray is a contiguous part of an array.
 
Example 1:
Input: nums = [1,2,1,2,3], k = 2
Output: 7
Explanation: Subarrays formed with exactly 2 different integers: [1,2], [2,1], [1,2], [2,3], [1,2,1], [2,1,2], [1,2,1,2]
Example 2:
Input: nums = [1,2,1,3,4], k = 3
Output: 3
Explanation: Subarrays formed with exactly 3 different integers: [1,2,1,3], [2,1,3], [1,3,4].

Solution:
class Solution {
    public int findCount(int[] nums,int k){
        int len = nums.length;
        int right = 0,left = 0,max = 0;
        HashMap<Integer,Integer> map = new HashMap<>();
        while(right<len){
            map.put(nums[right],map.getOrDefault(nums[right],0)+1);

            while(map.size() > k){
               map.put(nums[left],map.get(nums[left])-1);
               if(map.get(nums[left]) == 0)
                    map.remove(nums[left]);
               left++;
            }
            if(map.size() <= k)
                max += right-left+1;
            right++;
        }

        return max;
    }
    public int subarraysWithKDistinct(int[] nums, int k) {
        return findCount(nums,k)-findCount(nums,k-1);
        
    }
}
76. Minimum Window Substring

Hard

Companies:
 Facebook ✯   Amazon ✯   LinkedIn ✯   Lyft ✯   Microsoft ✯   Airbnb   Apple   Adobe   Snapchat   Oracle  

Hint
Given two strings s and t of lengths m and n respectively, return the minimum window 
substring

 of s such that every character in t (including duplicates) is included in the window. If there is no such substring, return the empty string "".

The testcases will be generated such that the answer is unique.
 
Example 1:
Input: s = "ADOBECODEBANC", t = "ABC"
Output: "BANC"
Explanation: The minimum window substring "BANC" includes 'A', 'B', and 'C' from string t.
Example 2:
Input: s = "a", t = "a"
Output: "a"
Explanation: The entire string s is the minimum window.
Example 3:
Input: s = "a", t = "aa"
Output: ""
Explanation: Both 'a's from t must be included in the window.
Since the largest window of s only has one 'a', return empty string.
 
Constraints:
* m == s.length
* n == t.length
* 1 <= m, n <= 105
* s and t consist of uppercase and lowercase English letters.
 
Follow up: Could you find an algorithm that runs in O(m + n) time?
  2. Add Two Numbers

Medium

Companies:
 Amazon ✯   Apple ✯   Facebook ✯   Microsoft ✯   Bloomberg ✯   Google   Adobe   Yahoo   Oracle   Uber   JPMorgan   SAP   Capital One   Visa   Huawei  

You are given two non-empty linked lists representing two non-negative integers. The digits are stored in reverse order, and each of their nodes contains a single digit. Add the two numbers and return the sum as a linked list.
You may assume the two numbers do not contain any leading zero, except the number 0 itself.
 
Example 1:
￼
Input: l1 = [2,4,3], l2 = [5,6,4]
Output: [7,0,8]
Explanation: 342 + 465 = 807.
Example 2:
Input: l1 = [0], l2 = [0]
Output: [0]
Example 3:
Input: l1 = [9,9,9,9,9,9,9], l2 = [9,9,9,9]
Output: [8,9,9,9,0,0,0,1]
 
Constraints:
* The number of nodes in each linked list is in the range [1, 100].
* 0 <= Node.val <= 9
* It is guaranteed that the list represents a number that does not have leading zeros.
  Solution:
/**
* Definition for singly-linked list.
* public class ListNode {
* int val;
* ListNode next;
* ListNode() {}
* ListNode(int val) { this.val = val; }
* ListNode(int val, ListNode next) { this.val = val; this.next = next; }
* }
*/
class Solution {
public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
ListNode temp1 = l1;
ListNode temp2 = l2;
int carry = 0;
ListNode dummy = new ListNode(-1);
ListNode curr = dummy;

while(temp1 != null || temp2 != null || carry != 0){
    int sum = carry;
    if(temp1 != null) sum = sum+temp1.val;
    if(temp2 != null) sum = sum+temp2.val;
    ListNode newNode = new ListNode(sum % 10);
    carry = sum/10;
    curr.next = newNode;
    curr = curr.next;

    if(temp1 != null) temp1 = temp1.next;
    if(temp2 != null) temp2 = temp2.next;

}
// if(carry != 0){
//     ListNode leftOver = new ListNode(carry);
//     curr.next = leftOver;

// }
return dummy.next;

}
}


328. Odd Even Linked List

Medium

Companies:
 Facebook ✯   Amazon ✯   Adobe ✯   eBay ✯   tiktok ✯  

Given the head of a singly linked list, group all the nodes with odd indices together followed by the nodes with even indices, and return the reordered list.
The first node is considered odd, and the second node is even, and so on.
Note that the relative order inside both the even and odd groups should remain as it was in the input.
You must solve the problem in O(1) extra space complexity and O(n) time complexity.
 
Example 1:
￼
Input: head = [1,2,3,4,5]
Output: [1,3,5,2,4]
Example 2:
￼
Input: head = [2,1,3,5,6,4,7]
Output: [2,3,6,7,1,5,4]
 
Constraints:
* The number of nodes in the linked list is in the range [0, 104].
* -106 <= Node.val <= 106

Solution:
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode() {}
 *     ListNode(int val) { this.val = val; }
 *     ListNode(int val, ListNode next) { this.val = val; this.next = next; }
 * }
 */
class Solution {
    public ListNode oddEvenList(ListNode head) {
        
        if(head == null || head.next == null) return head;

        ListNode even = head.next;
        ListNode evenHead = head.next;
        ListNode odd = head;        
        
        while(even != null && even.next != null){
           odd.next = odd.next.next;
           even.next = even.next.next;

           odd = odd.next;
           even = even.next;
        }
        odd.next = evenHead;
        return head;
    }
}


Sort a linked list of 0s, 1s and 2s

Given a linked list where nodes can contain values 0s, 1s, and 2s only. The task is to segregate 0s, 1s, and 2s linked list such that all zeros segregate to the head side, 2s at the end of the linked list, and 1s in the middle of 0s and 2s.

Examples:
Input: LinkedList: 1->2->2->1->2->0->2->2 
Output: 0->1->1->2->2->2->2->2 
Explanation: All the 0s are segregated to the left end of the linked list, 2s to the right end of the list, and 1s in between.
￼

Input: LinkedList: 2->2->0->1 
Output: 0->1->2->2 
Explanation: After arranging all the 0s,1s and 2s in the given format, the output will be 0 1 2 2.
￼

Expected Time Complexity: O(n). Expected Auxiliary Space: O(n).
Constraints: 1 <= no. of nodes <= 106 0 <= node->data <= 2
Try more examples

Company Tags
Amazon,Microsoft,MakeMyTrip

Soluion:
class Solution {
    // Function to sort a linked list of 0s, 1s and 2s.
    static Node segregate(Node head) {
        if (head == null || head.next == null) return head; // Edge case: empty or single-node list

        // Dummy nodes to represent the start of 0s, 1s, and 2s lists
        Node zeroH = new Node(-1);
        Node oneH = new Node(-1);
        Node twoH = new Node(-1);

        // Pointers to traverse and build the segregated lists
        Node z = zeroH, o = oneH, t = twoH;

        Node temp = head;

        // Traverse the original list and distribute nodes into separate lists
        while (temp != null) {
            if (temp.data == 0) {
                z.next = temp;
                z = z.next;
            } else if (temp.data == 1) {
                o.next = temp;
                o = o.next;
            } else {
                t.next = temp;
                t = t.next;
            }
            temp = temp.next;
        }

        // Connect the segregated lists
        z.next = (oneH.next != null) ? oneH.next : twoH.next;
        o.next = twoH.next;
        t.next = null; // Ensure the last node of the 2s list points to null

        // Return the head of the new list (skipping the dummy node)
        return zeroH.next;
    }
}

19. Remove Nth Node From End of List

Medium

Topics

Companies:
 Facebook ✯   Amazon ✯   Microsoft ✯   Google ✯   Bloomberg ✯   Walmart Global Tech   Apple   Uber  

Hint
Given the head of a linked list, remove the nth node from the end of the list and return its head.
 
Example 1:
￼
Input: head = [1,2,3,4,5], n = 2
Output: [1,2,3,5]
Example 2:
Input: head = [1], n = 1
Output: []
Example 3:
Input: head = [1,2], n = 1
Output: [1]
 
Constraints:
* The number of nodes in the list is sz.
* 1 <= sz <= 30
* 0 <= Node.val <= 100
* 1 <= n <= sz

Solution:
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode() {}
 *     ListNode(int val) { this.val = val; }
 *     ListNode(int val, ListNode next) { this.val = val; this.next = next; }
 * }
 */
class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
        if(head == null) return head;
        ListNode temp = head;
        ListNode fast = head;
        ListNode slow = head;

        for(int i = 0;i<n;i++)
            fast = fast.next;

        if(fast == null)
            return head = head.next;

        while(fast.next != null){
            fast = fast.next;
            slow = slow.next;
        }

        ListNode delNode = slow.next;
        slow.next = slow.next.next;
        return head;        
    }
}

206. Reverse Linked List

Companies:
 Amazon ✯   Microsoft ✯   Apple ✯   Bloomberg ✯   Facebook ✯   Google   Yandex   Intuit   Nvidia  

Given the head of a singly linked list, reverse the list, and return the reversed list.
 
Example 1:
￼
Input: head = [1,2,3,4,5]
Output: [5,4,3,2,1]
Example 2:
￼
Input: head = [1,2]
Output: [2,1]
Example 3:
Input: head = []
Output: []
 
Constraints:
* The number of nodes in the list is the range [0, 5000].
* -5000 <= Node.val <= 5000
 
Follow up: A linked list can be reversed either iteratively or recursively. Could you implement both?
  Solution:
class Solution {
    public ListNode reverseList(ListNode head) {
        ListNode temp = head;
        ListNode prev = null;

        while(temp != null){
            ListNode front = temp.next;
            temp.next = prev;
            prev = temp;
            temp = front;            
        }
        return prev;
        
    }
}


234. Palindrome Linked List

Companies:
 Facebook ✯   Amazon ✯   Microsoft ✯   Apple ✯   Bloomberg ✯   Google   Adobe   ServiceNow   VMware   Yahoo   Intuit  

Given the head of a singly linked list, return true if it is a 
palindrome

 or false otherwise.

 
Example 1:
￼
Input: head = [1,2,2,1]
Output: true
Example 2:
￼
Input: head = [1,2]
Output: false
 
Constraints:
* The number of nodes in the list is in the range [1, 105].
* 0 <= Node.val <= 9
 
Follow up: Could you do it in O(n) time and O(1) space?

Solution:
 class Solution {
    public ListNode reverse(ListNode head){
        ListNode temp = head;
        ListNode prev = null;
        while(temp != null){
            ListNode front = temp.next;
            temp.next = prev;
            prev = temp;
            temp = front;
        }
        return prev;
    }
    public boolean isPalindrome(ListNode head) {
        
        ListNode temp = head;
        ListNode slow = head;
        ListNode fast = head;

        while(fast.next != null && fast.next.next != null){
            slow = slow.next;
            fast = fast.next.next;
        }

        ListNode newHead = reverse(slow.next);
        ListNode first = head;
        ListNode second = newHead;

        while(second != null){
            if(first.val  != second.val){
                reverse(newHead);
                return false;     
            }
            first = first.next;
            second = second.next;
        }
        reverse(newHead);
        return true;
    }
}


Add 1 to a Linked List Number

Difficulty: Medium

You are given a linked list where each element in the list is a node and have an integer data. You need to add 1 to the number formed by concatinating all the list node numbers together and return the head of the modified linked list. 

Note: The head represents the first element of the given array.
Examples :
Input: LinkedList: 4->5->6 
Output: 457
￼
Explanation: 4->5->6 represents 456 and when 1 is added it becomes 457.
Input: LinkedList: 1->2->3 
Output: 124
￼
 
Explanation: 1->2->3 represents 123 and when 1 is added it becomes 124.
Expected Time Complexity: O(n) Expected Auxiliary Space: O(1)
Constraints: 1 <= len(list) <= 105 0 <= list[i] <= 9
Try more examples
Company Tags

Amazon

Solution:  class Solution {
    public int recursive(Node temp){
        if(temp == null) return 1;
        int carry = recursive(temp.next);
        temp.data = temp.data + carry;
        if(temp.data <10){
            return 0;
        }
        temp.data = 0;
        return 1;
    }
    public Node addOne(Node head) {
        
        int carry = recursive(head);
        if(carry ==1){
            Node newNode = new Node(1);
            newNode.next = head;
            return newNode;
        }
        return head;
    }
}   160. Intersection of Two Linked Lists
Solved

Topics

Companies:
Microsoft ✯   Amazon ✯   LinkedIn ✯   Facebook ✯   Adobe ✯   Nvidia   tiktok   Airbnb  

Given the heads of two singly linked-lists headA and headB, return the node at which the two lists intersect. If the two linked lists have no intersection at all, return null.
For example, the following two linked lists begin to intersect at node c1:
￼
The test cases are generated such that there are no cycles anywhere in the entire linked structure.
Note that the linked lists must retain their original structure after the function returns.
Custom Judge:
The inputs to the judge are given as follows (your program is not given these inputs):
* intersectVal - The value of the node where the intersection occurs. This is 0 if there is no intersected node.
* listA - The first linked list.
* listB - The second linked list.
* skipA - The number of nodes to skip ahead in listA (starting from the head) to get to the intersected node.
* skipB - The number of nodes to skip ahead in listB (starting from the head) to get to the intersected node.
The judge will then create the linked structure based on these inputs and pass the two heads, headA and headB to your program. If you correctly return the intersected node, then your solution will be accepted.
 
Example 1:
￼
Input: intersectVal = 8, listA = [4,1,8,4,5], listB = [5,6,1,8,4,5], skipA = 2, skipB = 3
Output: Intersected at '8'
Explanation: The intersected node's value is 8 (note that this must not be 0 if the two lists intersect).
From the head of A, it reads as [4,1,8,4,5]. From the head of B, it reads as [5,6,1,8,4,5]. There are 2 nodes before the intersected node in A; There are 3 nodes before the intersected node in B.
- Note that the intersected node's value is not 1 because the nodes with value 1 in A and B (2nd node in A and 3rd node in B) are different node references. In other words, they point to two different locations in memory, while the nodes with value 8 in A and B (3rd node in A and 4th node in B) point to the same location in memory.
Example 2:
￼
Input: intersectVal = 2, listA = [1,9,1,2,4], listB = [3,2,4], skipA = 3, skipB = 1
Output: Intersected at '2'
Explanation: The intersected node's value is 2 (note that this must not be 0 if the two lists intersect).
From the head of A, it reads as [1,9,1,2,4]. From the head of B, it reads as [3,2,4]. There are 3 nodes before the intersected node in A; There are 1 node before the intersected node in B.
Example 3:
￼
Input: intersectVal = 0, listA = [2,6,4], listB = [1,5], skipA = 3, skipB = 2
Output: No intersection
Explanation: From the head of A, it reads as [2,6,4]. From the head of B, it reads as [1,5]. Since the two lists do not intersect, intersectVal must be 0, while skipA and skipB can be arbitrary values.
Explanation: The two lists do not intersect, so return null.
 
Constraints:
* The number of nodes of listA is in the m.
* The number of nodes of listB is in the n.
* 1 <= m, n <= 3 * 104
* 1 <= Node.val <= 105
* 0 <= skipA <= m
* 0 <= skipB <= n
* intersectVal is 0 if listA and listB do not intersect.
* intersectVal == listA[skipA] == listB[skipB] if listA and listB intersect.
 
Follow up: Could you write a solution that runs in O(m + n) time and use only O(1) memory?


Solution:
public class Solution {
    public ListNode getIntersectionNode(ListNode headA, ListNode headB) {

        if(headA == null || headB == null) return null;

        ListNode temp1 = headA;
        ListNode temp2 = headB;

        while(temp1 != temp2){
            temp1 = temp1.next;
            temp2 = temp2.next;

            if(temp1 == temp2) return temp1;

            if(temp1 == null) temp1 = headB;
            if(temp2 == null) temp2 = headA;
        }
        return temp1;
    }
}


2095. Delete the Middle Node of a Linked List

Medium

Companies:
 Adobe ✯   Amazon ✯  

Hint
You are given the head of a linked list. Delete the middle node, and return the head of the modified linked list.
The middle node of a linked list of size n is the ⌊n / 2⌋th node from the start using 0-based indexing, where ⌊x⌋ denotes the largest integer less than or equal to x.
* For n = 1, 2, 3, 4, and 5, the middle nodes are 0, 1, 1, 2, and 2, respectively.
 
Example 1:
￼
Input: head = [1,3,4,7,1,2,6]
Output: [1,3,4,1,2,6]
Explanation:
The above figure represents the given linked list. The indices of the nodes are written below.
Since n = 7, node 3 with value 7 is the middle node, which is marked in red.
We return the new list after removing this node. 
Example 2:
￼
Input: head = [1,2,3,4]
Output: [1,2,4]
Explanation:
The above figure represents the given linked list.
For n = 4, node 2 with value 3 is the middle node, which is marked in red.
Example 3:
￼
Input: head = [2,1]
Output: [2]
Explanation:
The above figure represents the given linked list.
For n = 2, node 1 with value 1 is the middle node, which is marked in red.
Node 0 with value 2 is the only node remaining after removing node 1.
 
Constraints:
* The number of nodes in the list is in the range [1, 105].
* 1 <= Node.val <= 105

Solution:

class Solution {
    public ListNode deleteMiddle(ListNode head) {
        if(head == null || head.next == null) return null;
        ListNode slow = head;
        ListNode fast = head;
        ListNode temp = head;
        fast = fast.next.next;
        while(fast != null && fast.next != null){
            slow = slow.next;
            fast = fast.next.next;
        }
        slow.next = slow.next.next;
        return temp;
    }
}

142. Linked List Cycle II

Medium

Companies
 Amazon ✯   Microsoft ✯  


Given the head of a linked list, return the node where the cycle begins. If there is no cycle, return null.
There is a cycle in a linked list if there is some node in the list that can be reached again by continuously following the next pointer. Internally, pos is used to denote the index of the node that tail's next pointer is connected to (0-indexed). It is -1 if there is no cycle. Note that pos is not passed as a parameter.
Do not modify the linked list.
 
Example 1:
￼
Input: head = [3,2,0,-4], pos = 1
Output: tail connects to node index 1
Explanation: There is a cycle in the linked list, where tail connects to the second node.
Example 2:
￼
Input: head = [1,2], pos = 0
Output: tail connects to node index 0
Explanation: There is a cycle in the linked list, where tail connects to the first node.
Example 3:
￼
Input: head = [1], pos = -1
Output: no cycle
Explanation: There is no cycle in the linked list.
 
Constraints:
* The number of the nodes in the list is in the range [0, 104].
* -105 <= Node.val <= 105
* pos is -1 or a valid index in the linked-list.
 
Follow up: Can you solve it using O(1) (i.e. constant) memory?

Solution:
 public class Solution {
    public ListNode firstNode(ListNode slow ,ListNode fast){
        ListNode ret = null;
        while(slow != fast){
            slow = slow.next;
            fast = fast.next;
        }
        return slow;        
    }
    public ListNode detectCycle(ListNode head) {
        ListNode temp = head;
        ListNode slow = head;
        ListNode fast = head;

        while(fast != null && fast.next != null){
            slow = slow.next;
            fast = fast.next.next;
            if(slow == fast){
                slow = head;
                return firstNode(slow,fast);
            }
        }
        return null;
    }
}

Delete all occurrences of a given key in a doubly linked list


Difficulty: Medium

You are given the head_ref of a doubly Linked List and a Key. Your task is to delete all occurrences of the given key if it is present and return the new DLL.
Example1:
Input: 2<->2<->10<->8<->4<->2<->5<->2 2 Output: 10<->8<->4<->5 Explanation: All Occurences of 2 have been deleted.

Example2:
Input: 9<->1<->3<->4<->5<->1<->8<->4 9 Output: 1<->3<->4<->5<->1<->8<->4 Explanation: All Occurences of 9 have been deleted.
Your Task:
Complete the function void deleteAllOccurOfX(struct Node** head_ref, int key), which takes the reference of the head pointer and an integer value key. Delete all occurrences of the key from the given DLL.
Expected Time Complexity: O(N).
Expected Auxiliary Space: O(1).
Constraints:
1<=Number of Nodes<=105
0<=Node Value <=109

Solution:

class Solution {
    static Node deleteAllOccurOfX(Node head, int x) {
        if (head == null) return null; // Edge case: Empty list

        Node dummy = new Node(); 
        dummy.next = head;
        head.prev = dummy;
        
        Node temp = head;
        
        while (temp != null) {
            if (temp.data == x) {
                if (temp.prev != null) temp.prev.next = temp.next;
                if (temp.next != null) temp.next.prev = temp.prev;
            }
            temp = temp.next; 
        }
        return dummy.next;
    }
}




Find pairs with given sum in doubly linked list

Given a sorted doubly linked list of positive distinct elements, the task is to find pairs in a doubly-linked list whose sum is equal to given value target.
 
Example 1:
Input: 1 <-> 2 <-> 4 <-> 5 <-> 6 <-> 8 <-> 9 target = 7 
Output: (1, 6), (2,5) 
Explanation: We can see that there are two pairs (1, 6) and (2,5) with sum 7.
 
Example 2:
Input: 1 <-> 5 <-> 6 target = 6 
Output: (1,5) 
Explanation: We can see that there is one pairs (1, 5) with sum 6.
 
Your Task: You don't need to read input or print anything. Your task is to complete the function findPairsWithGivenSum() which takes head node of the doubly linked list and an integer target as input parameter and returns an array of pairs. If there is no such pair return empty array.
Expected Time Complexity: O(N) Expected Auxiliary Space: O(1) Constraints: 1 <= N <= 105 1 <= target <= 105
Try more examples

class Solution {
    public static Node findTail(Node head){
        Node temp = head;
        while(temp.next != null){
            temp =  temp.next;
        }
        return temp;
        
    }
    public static ArrayList<ArrayList<Integer>> findPairsWithGivenSum(int target, Node head) {
        if(head == null) return null;
        
        ArrayList<ArrayList<Integer>> ret = new ArrayList<>();
        
        Node tail =  findTail(head);
        Node left = head;
        Node right = tail;
        while(left.data < right.data){
            if(left.data + right.data == target){
                
                ArrayList<Integer> lst = new ArrayList<>();
                lst.add(left.data);
                lst.add(right.data);
                ret.add(lst);
                left = left.next;
                right = right.prev;
                
            }
            else if(left.data + right.data < target){
                left = left.next;
            }
            else
                right = right.prev;
        }
        return ret;
        
    }
} 

25. Reverse Nodes in k-Group

Hard


Companies:
 Amazon ✯   Microsoft ✯   Capital One ✯   Facebook ✯   Google ✯   Bloomberg   Yahoo   ByteDance   Zoom   
Given the head of a linked list, reverse the nodes of the list k at a time, and return the modified list.
k is a positive integer and is less than or equal to the length of the linked list. If the number of nodes is not a multiple of k then left-out nodes, in the end, should remain as it is.
You may not alter the values in the list's nodes, only nodes themselves may be changed.
 
Example 1:
￼
Input: head = [1,2,3,4,5], k = 2
Output: [2,1,4,3,5]
Example 2:
￼
Input: head = [1,2,3,4,5], k = 3
Output: [3,2,1,4,5]
 
Constraints:
* The number of nodes in the list is n.
* 1 <= k <= n <= 5000
* 0 <= Node.val <= 1000
 
Follow-up: Can you solve the problem in O(1) extra memory space?




class Solution {
    public ListNode getKthNode(ListNode head,int k){
        ListNode temp = head;
        while(temp !=null && k >1){
            temp = temp.next;
            k--;
        }
        return temp;

    }
    public ListNode reverseNodes(ListNode head){
        ListNode temp = head;
        ListNode prev = null;
        while(temp!= null){
            ListNode front = temp.next;
            temp.next = prev;
            prev = temp;
            temp = front;
        }
        return prev;

    }
    public ListNode reverseKGroup(ListNode head, int k) {
        ListNode temp = head;
        ListNode prevLast = null;
        while(temp != null){

            ListNode kthNode = getKthNode(temp,k);
            if(kthNode == null){
                if(prevLast != null)
                    prevLast.next = temp;
                break;
            }
            ListNode nextNode = kthNode.next;
            kthNode.next = null;

            ListNode rev = reverseNodes(temp);
            if(temp == head){
                head = kthNode;
            }
            else{
                prevLast.next = kthNode;
            }
            prevLast = temp;
            temp = nextNode;

        }
        return head;
    }
}  61. Rotate List

Medium

Companies:
 Microsoft ✯   Bloomberg ✯  

Given the head of a linked list, rotate the list to the right by k places.
 
Example 1:
￼
Input: head = [1,2,3,4,5], k = 2
Output: [4,5,1,2,3]
Example 2:
￼
Input: head = [0,1,2], k = 4
Output: [2,0,1]
 
Constraints:
* The number of nodes in the list is in the range [0, 500].
* -100 <= Node.val <= 100
* 0 <= k <= 2 * 109

Solution:

class Solution {
    public ListNode findNewLast(ListNode head,int beforeLast){
        int count = 1;
        while(head !=null){
            if(count == beforeLast) return head;
            count++;
            head = head.next;
        }
        return head;
    }
    public ListNode rotateRight(ListNode head, int k) {
        if(head == null || k == 0) return head;
        ListNode tail = head;
        int len = 1;
        while(tail.next != null){
            len++;
            tail = tail.next;
        }
        if(k % len == 0) return head;
        k = k % len;
        tail.next = head;
        ListNode newTail = findNewLast(head,len-k);
        head = newTail.next;
        newTail.next = null;
        return head;
    }
}   21. Merge Two Sorted Lists

Companies:
 Amazon ✯   Microsoft ✯   Facebook ✯   Adobe ✯   Oracle ✯   Uber   Google   Bloomberg   Shopee   Accenture  

You are given the heads of two sorted linked lists list1 and list2.
Merge the two lists into one sorted list. The list should be made by splicing together the nodes of the first two lists.
Return the head of the merged linked list.
 
Example 1:
￼
Input: list1 = [1,2,4], list2 = [1,3,4]
Output: [1,1,2,3,4,4]
Example 2:
Input: list1 = [], list2 = []
Output: []
Example 3:
Input: list1 = [], list2 = [0]
Output: [0]
 
Constraints:
* The number of nodes in both lists is in the range [0, 50].
* -100 <= Node.val <= 100
* Both list1 and list2 are sorted in non-decreasing order


Solution:
class Solution {
    public ListNode mergeTwoLists(ListNode list1, ListNode list2) {
        if(list1 == null) return list2;
        if(list1 == null) return list1;
        if(list1 == null && list2 == null) return null;

        ListNode temp1 = list1;
        ListNode temp2 = list2;
        ListNode dummy = new ListNode(-1);
        ListNode temp = dummy;
        
        while(temp1 != null && temp2 != null){
            if(temp1.val < temp2.val){
                temp.next = temp1;
                temp = temp.next;
                temp1 = temp1.next;
            }
            else{
                temp.next = temp2;
                temp = temp.next;
                temp2 = temp2.next;

            }
        }
        if(temp1 != null){
            temp.next = temp1;
        }
        else{
            temp.next= temp2;
        }

        return dummy.next;
        
    }
}




Flattening a Linked List


Difficulty: Medium

Given a linked list containing n head nodes where every node in the linked list contains two pointers: (i) next points to the next node in the list. (ii) bottom pointer to a sub-linked list where the current node is the head. Each of the sub-linked lists nodes and the head nodes are sorted in ascending order based on their data. Your task is to flatten the linked list such that all the nodes appear in a single level while maintaining the sorted order.
Note: 1. ↓ represents the bottom pointer and -> represents the next pointer. 2. The flattened list will be printed using the bottom pointer instead of the next pointer.
Examples:
Input:
￼
 Output: 5-> 7-> 8-> 10 -> 19-> 20-> 22-> 28-> 30-> 35-> 40-> 45-> 50. Explanation: 
Bottom pointer of 5 is pointing to 7.
Bottom pointer of 7 is pointing to 8.
Bottom pointer of 8 is pointing to 10 and so on.
Input:
￼
 
Output: 5-> 7-> 8-> 10-> 19-> 22-> 28-> 30-> 50 Explanation:
Bottom pointer of 5 is pointing to 7.
Bottom pointer of 7 is pointing to 8.
Bottom pointer of 8 is pointing to 10 and so on.
Constraints: 0 <= n <= 100 1 <= number of nodes in sub-linked list(mi) <= 50 1 <= node->data <= 104
Try more examples

Companies:

Paytm,Flipkart,Amazon,Microsoft,Snapdeal,24*7 Innovation Labs,Payu,Visa,Goldman Sachs,Qualcomm,Drishti-Soft



Solution:
class Solution {
    public static Node mergeLinkedLists(Node list1,Node list2){
        Node dummy = new Node(-1);
        Node temp = dummy;
        while(list1 != null && list2 != null){
            if(list1.data < list2.data){
                temp.bottom = list1;
                temp = list1;
                list1 = list1.bottom;
            }
            else{
                temp.bottom = list2;
                temp = list2;
                list2 = list2.bottom;
            }
            temp.next = null;
        }
        
        if(list1 != null) 
                temp.bottom = list1;
            else
                temp.bottom = list2;
                
        return dummy.bottom;
        
    }
    Node flatten(Node root) {
        if(root == null || root.next == null) return root;
        Node mergedHead = flatten(root.next);
        return mergeLinkedLists(root,mergedHead);
    }
}  

23. Merge k Sorted Lists

Hard

Companies:
 Facebook ✯   Amazon ✯   Microsoft ✯   Apple ✯   Google ✯   ByteDance   VMware   Adobe   Indeed   LinkedIn   Oracle   Yandex   Bloomberg   Walmart Global Tech   Shopee   tiktok   Sprinklr   TuSimple  

You are given an array of k linked-lists lists, each linked-list is sorted in ascending order.
Merge all the linked-lists into one sorted linked-list and return it.
 
Example 1:
Input: lists = [[1,4,5],[1,3,4],[2,6]]
Output: [1,1,2,3,4,4,5,6]
Explanation: The linked-lists are:
[
  1->4->5,
  1->3->4,
  2->6
]
merging them into one sorted list:
1->1->2->3->4->4->5->6
Example 2:
Input: lists = []
Output: []
Example 3:
Input: lists = [[]]
Output: []
 
Constraints:
* k == lists.length
* 0 <= k <= 104
* 0 <= lists[i].length <= 500
* -104 <= lists[i][j] <= 104
* lists[i] is sorted in ascending order.
* The sum of lists[i].length will not exceed 104


Solution:  /**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode() {}
 *     ListNode(int val) { this.val = val; }
 *     ListNode(int val, ListNode next) { this.val = val; this.next = next; }
 * }
 */

class Solution {
    public ListNode mergeKLists(ListNode[] lists) {
        if(lists == null || lists.length == 0) return null;
        
        PriorityQueue<ListNode> minHeap = new PriorityQueue<>((a,b)->a.val-b.val);
        for(ListNode node : lists){
            if(node != null)
                minHeap.offer(node);
        }
        ListNode dummy = new ListNode(0);
        ListNode temp = dummy;
        while(!minHeap.isEmpty()){
            ListNode minNode =  minHeap.poll();
            temp.next = minNode;
            temp = minNode;

            if(minNode.next != null)
                minHeap.offer(minNode.next);
        }

        return dummy.next;
         
    }
}

148. Sort List

Medium

Companies:
 Facebook ✯   Microsoft ✯   Amazon ✯   ByteDance ✯   Apple ✯  

Given the head of a linked list, return the list after sorting it in ascending order.
 
Example 1:
￼
Input: head = [4,2,1,3]
Output: [1,2,3,4]
Example 2:
￼
Input: head = [-1,5,3,4,0]
Output: [-1,0,3,4,5]
Example 3:
Input: head = []
Output: []
 
Constraints:
* The number of nodes in the list is in the range [0, 5 * 104].
* -105 <= Node.val <= 105
 
Follow up: Can you sort the linked list in O(n logn) time and O(1) memory (i.e. constant space)?

Solution:
class Solution {
    public ListNode findMiddle(ListNode head){
        ListNode temp = head;
        ListNode slow = temp;
        ListNode fast = temp.next;
        while(fast != null && fast.next != null){
            slow = slow.next;
            fast = fast.next.next;
        }
        return slow;
    }
    public ListNode mergeLists(ListNode left,ListNode right){
        ListNode dummy = new ListNode(1);
        ListNode temp = dummy;
        while(left != null && right != null){
            if(left.val < right.val){
                temp.next = left;
                temp = left;
                left = left.next;
            }
            else{
                temp.next = right;
                temp = right;
                right = right.next;
            }
        }
        if(left != null)
            temp.next = left;
        else
            temp.next = right;
        return dummy.next;
    }
    public ListNode sortList(ListNode head) {
        if(head == null || head.next == null) return head;

        ListNode midHead = findMiddle(head);

        ListNode slowHead = head;
        ListNode fastHead = midHead.next;
        midHead.next = null;

        ListNode left =  sortList(slowHead);
        ListNode right =  sortList(fastHead);
        return mergeLists(left,right);
    }
}

138. Copy List with Random Pointer
Solved

Medium

Topics

Companies:
 Facebook ✯   Flipkart ✯   Morgan Stanley ✯   OYO ✯   Snapdeal ✯   DE Shaw   MakeMyTrip   Ola   Walmart   Adobe   BankBazaar   Amazon   Myntra   Cars 24   Paytm   Meesho   UrbanClap   Goldman Sachs   Sprinklr   Pegasystems   Western Digital   Times Internet   Credit Suisse   Greatwits Services Pvt Ltd   Citrix   Cargo Flash pvt   Aditya Birla group   Microsoft   Bloomberg   Google   Apple  


Hint
A linked list of length n is given such that each node contains an additional random pointer, which could point to any node in the list, or null.
Construct a deep copy of the list. The deep copy should consist of exactly n brand new nodes, where each new node has its value set to the value of its corresponding original node. Both the next and random pointer of the new nodes should point to new nodes in the copied list such that the pointers in the original list and copied list represent the same list state. None of the pointers in the new list should point to nodes in the original list.
For example, if there are two nodes X and Y in the original list, where X.random --> Y, then for the corresponding two nodes x and y in the copied list, x.random --> y.
Return the head of the copied linked list.
The linked list is represented in the input/output as a list of n nodes. Each node is represented as a pair of [val, random_index] where:
* val: an integer representing Node.val
* random_index: the index of the node (range from 0 to n-1) that the random pointer points to, or null if it does not point to any node.
Your code will only be given the head of the original linked list.
 
Example 1:
￼
Input: head = [[7,null],[13,0],[11,4],[10,2],[1,0]]
Output: [[7,null],[13,0],[11,4],[10,2],[1,0]]
Example 2:
￼
Input: head = [[1,1],[2,1]]
Output: [[1,1],[2,1]]
Example 3:
￼
Input: head = [[3,null],[3,0],[3,null]]
Output: [[3,null],[3,0],[3,null]]
 
Constraints:
* 0 <= n <= 1000
* -104 <= Node.val <= 104
* Node.random is null or is pointing to some node in the linked list.

Solution:
/*
// Definition for a Node.
class Node {
    int val;
    Node next;
    Node random;

    public Node(int val) {
        this.val = val;
        this.next = null;
        this.random = null;
    }
}
*/

class Solution {
    public void connectRandomPointers(Node head){
        Node temp = head;
        while(temp != null){
            Node ran = temp.random;
            temp.next.random =  ran != null ? ran.next : null;
            temp = temp.next.next;
        }

    }
    public void createDeepCopy(Node head){
        Node temp = head;
        while(temp != null){
            Node nextEle = temp.next;
            Node copy = new Node(temp.val);
            copy.next = nextEle;
            temp.next = copy;
            temp = nextEle;
        }

    }
    public Node getDeepCopy(Node head){
        Node dummy = new Node(1);
        Node temp = head;
        Node res = dummy;
        
        while(temp != null){
            res.next = temp.next;
            res = res.next;
            temp.next = temp.next != null ? temp.next.next:null;
            temp = temp.next;
        }
        return dummy.next;
    }
    public Node copyRandomList(Node head) {
        if(head == null) return null;
        createDeepCopy(head);
        connectRandomPointers(head);
        return getDeepCopy(head);

    }
}

1472. Design Browser History

Medium

Topics

Companies:
 Bloomberg ✯   Roblox ✯   Amazon ✯   Oracle ✯  

Hint
You have a browser of one tab where you start on the homepage and you can visit another url, get back in the history number of steps or move forward in the history number of steps.
Implement the BrowserHistory class:
* BrowserHistory(string homepage) Initializes the object with the homepage of the browser.
* void visit(string url) Visits url from the current page. It clears up all the forward history.
* string back(int steps) Move steps back in history. If you can only return x steps in the history and steps > x, you will return only x steps. Return the current url after moving back in history at most steps.
* string forward(int steps) Move steps forward in history. If you can only forward x steps in the history and steps > x, you will forward only x steps. Return the current url after forwarding in history at most steps.
 
Example:
Input:
["BrowserHistory","visit","visit","visit","back","back","forward","visit","forward","back","back"]
[["leetcode.com"],["google.com"],["facebook.com"],["youtube.com"],[1],[1],[1],["linkedin.com"],[2],[2],[7]]
Output:
[null,null,null,null,"facebook.com","google.com","facebook.com",null,"linkedin.com","google.com","leetcode.com"]

Explanation:
BrowserHistory browserHistory = new BrowserHistory("leetcode.com");
browserHistory.visit("google.com");       // You are in "leetcode.com". Visit "google.com"
browserHistory.visit("facebook.com");     // You are in "google.com". Visit "facebook.com"
browserHistory.visit("youtube.com");      // You are in "facebook.com". Visit "youtube.com"
browserHistory.back(1);                   // You are in "youtube.com", move back to "facebook.com" return "facebook.com"
browserHistory.back(1);                   // You are in "facebook.com", move back to "google.com" return "google.com"
browserHistory.forward(1);                // You are in "google.com", move forward to "facebook.com" return "facebook.com"
browserHistory.visit("linkedin.com");     // You are in "facebook.com". Visit "linkedin.com"
browserHistory.forward(2);                // You are in "linkedin.com", you cannot move forward any steps.
browserHistory.back(2);                   // You are in "linkedin.com", move back two steps to "facebook.com" then to "google.com". return "google.com"
browserHistory.back(7);                   // You are in "google.com", you can move back only one step to "leetcode.com". return "leetcode.com"
 
Constraints:
* 1 <= homepage.length <= 20
* 1 <= url.length <= 20
* 1 <= steps <= 100
* homepage and url consist of  '.' or lower case English letters.
* At most 5000 calls will be made to visit, back, and forward.

Solution:
class Node {
        String data;
        Node next;
        Node back;
        Node(String url){
            this.data = url;
            this.next = null;
            this.back = null;
        }

        Node(String url,Node next,Node back){
            this.data = url;
            this.next = next;
            this.back = back;
        }
    }
class BrowserHistory {

    Node currentPage;
    public BrowserHistory(String homepage) {

        this.currentPage = new Node(homepage);
    }
    
    public void visit(String url) {
        Node visit = new Node(url);
        currentPage.next = visit;
        visit.back = currentPage;
        currentPage = visit;
    }
    
    public String back(int steps) {
        while(steps > 0){
            if(currentPage.back != null){
                currentPage = currentPage.back;
            }
            else
                break;
            steps--;
        }
        return currentPage.data;
    }
    
    public String forward(int steps) {
        while(steps > 0){
            if(currentPage.next != null){
                currentPage = currentPage.next;
            }
            else
                break;
            steps--;
        }
        return currentPage.data;
    }
}

/**
 * Your BrowserHistory object will be instantiated and called as such:
 * BrowserHistory obj = new BrowserHistory(homepage);
 * obj.visit(url);
 * String param_2 = obj.back(steps);
 * String param_3 = obj.forward(steps);
 */


							STACKS&QUEUES
  225. Implement Stack using Queues
Solved

Companies:
 Amazon ✯   Accolite ✯   Microsoft ✯   OYO ✯   Snapdeal ✯   DE Shaw   Oracle   Adobe   Cisco   Grofers   CouponDunia   Kritikal Solutions   Paypal   Accenture   Big Basket   LinkedIn   Intuit   Samsung   American Express   Qualcomm   Dunzo   MakeMyTrip   Tata Consultancy Services (TCS)   Red Hat   JPMorgan Chase and Co.   Publicis Sapient   SAP Labs   Twilio   Kempston Global   Nagarro   IHS Markit   Incedo Inc.   Paytm   HashedIn   Nsquare   Bharti Airtel   Teradata   Nutanix   InMobi   Mindfire Solutions   Jio Platforms Limited   Philips   Docquity   Airtel   Blue Yonder   Guardian Life   Oportun   Attentive AI Solutions Pvt Ltd.   Windmill Smart Solution Pvt Limited   Impact Analytics   Cloudera   Navis   Indiamart   Genpact Pvt Ltd   Raja software  


Implement a last-in-first-out (LIFO) stack using only two queues. The implemented stack should support all the functions of a normal stack (push, top, pop, and empty).
Implement the MyStack class:
* void push(int x) Pushes element x to the top of the stack.
* int pop() Removes the element on the top of the stack and returns it.
* int top() Returns the element on the top of the stack.
* boolean empty() Returns true if the stack is empty, false otherwise.
Notes:
* You must use only standard operations of a queue, which means that only push to back, peek/pop from front, size and is empty operations are valid.
* Depending on your language, the queue may not be supported natively. You may simulate a queue using a list or deque (double-ended queue) as long as you use only a queue's standard operations.
 
Example 1:
Input
["MyStack", "push", "push", "top", "pop", "empty"]
[[], [1], [2], [], [], []]
Output
[null, null, null, 2, 2, false]

Explanation
MyStack myStack = new MyStack();
myStack.push(1);
myStack.push(2);
myStack.top(); // return 2
myStack.pop(); // return 2
myStack.empty(); // return False
 
Constraints:
* 1 <= x <= 9
* At most 100 calls will be made to push, pop, top, and empty.
* All the calls to pop and top are valid.
 
Follow-up: Can you implement the stack using only one queue?

Solution:

class MyStack {

    Queue<Integer> q = new LinkedList<Integer>();

    public MyStack() {
    }
    
    public void push(int x) {
        q.add(x);
        for(int i = 0;i<q.size()-1;i++){
            q.add(q.remove());
        }
    }
    
    public int pop() {
        return q.remove();
    }
    
    public int top() {
        return q.peek();
    }
    
    public boolean empty() {
        return q.size() == 0; 
    }
}  232. Implement Queue using Stacks

Companies:
 Amazon ✯   Microsoft ✯   Goldman Sachs ✯   eBay ✯   Google ✯  

Implement a first in first out (FIFO) queue using only two stacks. The implemented queue should support all the functions of a normal queue (push, peek, pop, and empty).
Implement the MyQueue class:
* void push(int x) Pushes element x to the back of the queue.
* int pop() Removes the element from the front of the queue and returns it.
* int peek() Returns the element at the front of the queue.
* boolean empty() Returns true if the queue is empty, false otherwise.
Notes:
* You must use only standard operations of a stack, which means only push to top, peek/pop from top, size, and is empty operations are valid.
* Depending on your language, the stack may not be supported natively. You may simulate a stack using a list or deque (double-ended queue) as long as you use only a stack's standard operations.
 
Example 1:
Input
["MyQueue", "push", "push", "peek", "pop", "empty"]
[[], [1], [2], [], [], []]
Output
[null, null, null, 1, 1, false]

Explanation
MyQueue myQueue = new MyQueue();
myQueue.push(1); // queue is: [1]
myQueue.push(2); // queue is: [1, 2] (leftmost is front of the queue)
myQueue.peek(); // return 1
myQueue.pop(); // return 1, queue is [2]
myQueue.empty(); // return false
 
Constraints:
* 1 <= x <= 9
* At most 100 calls will be made to push, pop, peek, and empty.
* All the calls to pop and peek are valid.
 
Follow-up: Can you implement the queue such that each operation is amortized O(1) time complexity? In other words, performing n operations will take overall O(n) time even if one of those operations may take longer.

Solution: class MyQueue {

    Stack<Integer> input = new Stack<>();
    Stack<Integer> output = new Stack<>();

    public MyQueue() {
        
    }
    
    public void push(int x) {
        while(!input.empty()){
            output.push(input.pop());
        }
        input.push(x);
        while(!output.empty()){
            input.push(output.pop());
        }
        
    }
    
    public int pop() {
        return input.pop();
    }
    
    public int peek() {
        return input.peek();
    }
    
    public boolean empty() {
        return input.empty();
    }
}


Difficulty: Medium

Given an infix expression in the form of string s. Convert this infix expression to a postfix expression.
* Infix expression: The expression of the form a op b. When an operator is in between every pair of operands.
* Postfix expression: The expression of the form a b op. When an operator is followed for every pair of operands.
Note: The order of precedence is: ^ greater than * equals to / greater than + equals to -. Ignore the right associativity of ^.
Examples :
Input: s = "a+b*(c^d-e)^(f+g*h)-i" 
Output: abcd^e-fgh*+^*+i- 

Explanation: After converting the infix expression into postfix expression, the resultant expression will be abcd^e-fgh*+^*+i-

Input: s = "A*(B+C)/D" 
Output: ABC+*D/ 
Explanation: After converting the infix expression into postfix expression, the resultant expression will be ABC+*D/

Input: s = "(a+b)*(c+d)" 
Output: ab+cd+*
Constraints: 1 ≤ s.length ≤ 30
Try more examples

Company Tags

Paytm,VMWare,Microsoft

Solution: class Solution {
    public static int findPriority(char ch){
        if(ch == '^')
            return 3;
        else if(ch == '*' || ch == '/')
            return 2;
        else if(ch == '+' || ch == '-')
            return 1;
        return -1;
        
    }
    // Function to convert an infix expression to a postfix expression.
    public static String infixToPostfix(String s) {
       Stack<Character> st = new Stack<>();
       int i = 0;
       int len = s.length();
       String res = "";
       while(i<len){
           if(s.charAt(i) >= 'A' && s.charAt(i) <='Z' ||
              s.charAt(i) >= 'a' && s.charAt(i) <= 'z' ||
              s.charAt(i) >= '0' && s.charAt(i) <= '9'){
                  res+= s.charAt(i);
              }
            else if(s.charAt(i) == '('){
                st.push(s.charAt(i));
            }
            else if(s.charAt(i) == ')'){
                while(!st.isEmpty() && st.peek() != '('){
                    res += st.peek();
                    st.pop();
                }
                st.pop();
                
            }
            else{
                while(!st.isEmpty() && findPriority(s.charAt(i)) <= findPriority(st.peek())){
                    res += st.peek();
                    st.pop();
                }
                st.push(s.charAt(i));
            }
            i++;
       }
       
       while(!st.isEmpty()){
           res += st.pop();
       }
       
       return res;
     
    }
}


155. Min Stack

Medium

Companies:
 Amazon ✯   Microsoft ✯   Bloomberg ✯   Facebook ✯   Google ✯   Salesforce   Adobe   Oracle  

Hint
Design a stack that supports push, pop, top, and retrieving the minimum element in constant time.
Implement the MinStack class:
* MinStack() initializes the stack object.
* void push(int val) pushes the element val onto the stack.
* void pop() removes the element on the top of the stack.
* int top() gets the top element of the stack.
* int getMin() retrieves the minimum element in the stack.
You must implement a solution with O(1) time complexity for each function.
 
Example 1:
Input
["MinStack","push","push","push","getMin","pop","top","getMin"]
[[],[-2],[0],[-3],[],[],[],[]]

Output
[null,null,null,null,-3,null,0,-2]

Explanation
MinStack minStack = new MinStack();
minStack.push(-2);
minStack.push(0);
minStack.push(-3);
minStack.getMin(); // return -3
minStack.pop();
minStack.top();    // return 0
minStack.getMin(); // return -2
 
Constraints:
* -231 <= val <= 231 - 1
* Methods pop, top and getMin operations will always be called on non-empty stacks.
* At most 3 * 104 calls will be made to push, pop, top, and getMin.
* 

Solution: 
class MinStack {
    Stack<Long> st = new Stack<>();
    Long mini =Long.MAX_VALUE;
    public MinStack() {
        
    }
    
    public void push(int value) {
        Long val = Long.valueOf(value);
        if(st.isEmpty()){
            st.push(val);
            mini = val;
        }
        else{
            if(val < mini){
                st.push(2*val - mini);
                mini = val;
            }
            else
                st.push(val);
        }
    }
    
    public void pop() {
        if(st.isEmpty()) return;
        Long val = st.pop();
        if(val < mini){
            mini = 2*mini - val;
        }
    }
    
    public int top() {
       Long val = st.peek();
       if(val < mini)
            return mini.intValue();
        return val.intValue();
    }
    
    public int getMin() {
        return mini.intValue();
    }
}

/**
 * Your MinStack object will be instantiated and called as such:
 * MinStack obj = new MinStack();
 * obj.push(val);
 * obj.pop();
 * int param_3 = obj.top();
 * int param_4 = obj.getMin();
 */
 
496. Next Greater Element I

Companies:
 Amazon ✯   Apple ✯   Bloomberg ✯   Microsoft ✯   Adobe ✯   Google   Uber   Facebook   Yahoo   Goldman Sachs  

The next greater element of some element x in an array is the first greater element that is to the right of x in the same array.
You are given two distinct 0-indexed integer arrays nums1 and nums2, where nums1 is a subset of nums2.
For each 0 <= i < nums1.length, find the index j such that nums1[i] == nums2[j] and determine the next greater element of nums2[j] in nums2. If there is no next greater element, then the answer for this query is -1.
Return an array ans of length nums1.length such that ans[i] is the next greater element as described above.
 
Example 1:
Input: nums1 = [4,1,2], nums2 = [1,3,4,2]
Output: [-1,3,-1]
Explanation: The next greater element for each value of nums1 is as follows:
- 4 is underlined in nums2 = [1,3,4,2]. There is no next greater element, so the answer is -1.
- 1 is underlined in nums2 = [1,3,4,2]. The next greater element is 3.
- 2 is underlined in nums2 = [1,3,4,2]. There is no next greater element, so the answer is -1.
Example 2:
Input: nums1 = [2,4], nums2 = [1,2,3,4]
Output: [3,-1]
Explanation: The next greater element for each value of nums1 is as follows:
- 2 is underlined in nums2 = [1,2,3,4]. The next greater element is 3.
- 4 is underlined in nums2 = [1,2,3,4]. There is no next greater element, so the answer is -1.
 
Constraints:
* 1 <= nums1.length <= nums2.length <= 1000
* 0 <= nums1[i], nums2[i] <= 104
* All integers in nums1 and nums2 are unique.
* All the integers of nums1 also appear in nums2.
 
Follow up: Could you find an O(nums1.length + nums2.length) solution?

Solution:
 class Solution {
    public int[] nextGreaterElement(int[] nums1, int[] nums2) {
        Stack<Integer> st = new Stack<>();
        int[] nge = new int[nums1.length];
        int[] mp = new int[1000000];
        for(int i = 0;i<nums2.length;i++){
            while(!st.isEmpty() && st.peek() < nums2[i]){
                mp[st.pop()] = nums2[i];
            }
            st.push(nums2[i]);
        }

        for(int i = 0;i<nums1.length;i++){
            int val = mp[nums1[i]];
            if(val == 0)
                nge[i] = -1;
            else
                nge[i] = val;
        }
        return nge;
    }
}


503. Next Greater Element II

Medium

Topics

Companies:
 Amazon ✯   TikTok ✯   Yahoo ✯   Apple ✯   Facebook ✯   Adobe   Google   Bloomberg   Microsoft   Samsung  

Given a circular integer array nums (i.e., the next element of nums[nums.length - 1] is nums[0]), return the next greater number for every element in nums.
The next greater number of a number x is the first greater number to its traversing-order next in the array, which means you could search circularly to find its next greater number. If it doesn't exist, return -1 for this number.
 
Example 1:
Input: nums = [1,2,1]
Output: [2,-1,2]
Explanation: The first 1's next greater number is 2; 
The number 2 can't find next greater number. 
The second 1's next greater number needs to search circularly, which is also 2.
Example 2:
Input: nums = [1,2,3,4,3]
Output: [2,3,4,-1,4]
 
Constraints:
* 1 <= nums.length <= 104
* -109 <= nums[i] <= 109
* 

Solution:

class Solution {
    public int[] nextGreaterElements(int[] nums) {
        Stack<Integer> st = new Stack<>();
        int len = nums.length;
        int[] nge = new int[len];
        for(int i = 2*len - 1;i >= 0;i--){
            while(!st.isEmpty() && st.peek() <= nums[i % len]){
                st.pop();
            }
            if(i < len){
                nge[i%len] = st.isEmpty() ? -1:st.peek();
            }
            st.push(nums[i%len]);
        }
        return nge;
    }
}
 
Smaller on Left

Difficulty: Medium  Companies:
Not asked just for practice

Given an array a of integers of length n, find the nearest smaller number for every element such that the smaller element is on left side.If no small element present on the left print -1.

Example 1:
Input: n = 3 a = {1, 6, 2} 
Output: -1 1 1 
Explaination: There is no number at the left of 1. Smaller number than 6 and 2 is 1.

Example 2:
Input: n = 6 a = {1, 5, 0, 3, 4, 5} 
Output: -1 1 -1 0 3 4 
Explaination: Upto 3 it is easy to see the smaller numbers. But for 4 the smaller numbers are 1, 0 and 3. But among them 3 is closest. Similary for 5 it is 4.

Your Task: You do not need to read input or print anything. Your task is to complete the function leftSmaller() which takes n and a as input parameters and returns the list of smaller numbers.

Expected Time Complexity: O(n) Expected Auxiliary Space: O(n)
Constraints: 1 ≤ n ≤ 10000 0 ≤ a[i] ≤ 104  
Try more examples

Solution:
class Solution{
    static List<Integer> leftSmaller(int n, int a[])
    {
        int len = a.length;
        Stack<Integer> st = new Stack<>();
        List<Integer> nse = new ArrayList<>();
        for(int i = 0;i<len;i++){
            while(!st.isEmpty() && st.peek() >= a[i]){
                st.pop();
            }
            nse.add(st.isEmpty() ? -1 : st.peek());
            st.push(a[i]);
        }
        return nse;
    }
}
  42. Trapping Rain Water

Hard

Topics

Companies:
 Amazon ✯   Goldman Sachs ✯   Facebook ✯   Bloomberg ✯   Microsoft ✯   Google   Apple   Adobe   Uber   Qualtrics   Rubrik   Snapchat   Intel   Oracle   Paypal   Tesla   Intuit   Citadel   Visa   ServiceNow   National Instruments   Sapient 

Given n non-negative integers representing an elevation map where the width of each bar is 1, compute how much water it can trap after raining.
 
Example 1:
￼
Input: height = [0,1,0,2,1,0,1,3,2,1,2,1]
Output: 6
Explanation: The above elevation map (black section) is represented by array [0,1,0,2,1,0,1,3,2,1,2,1]. In this case, 6 units of rain water (blue section) are being trapped.
Example 2:
Input: height = [4,2,0,3,2,5]
Output: 9
 
Constraints:
* n == height.length
* 1 <= n <= 2 * 104
* 0 <= height[i] <= 105

Solution:
class Solution {
    public int trap(int[] height) {
        int len = height.length;
        int left = 0,right = len-1;
        int lMax = 0,rMax = 0,tot = 0;
        while(left <= right){
            if(height[left] < height[right]){
                if(lMax > height[left]){
                    tot += lMax - height[left];
                }
                else
                    lMax = height[left];
                left++;
            }
            else{
                if(rMax > height[right]){
                    tot += rMax-height[right];
                }
                else
                    rMax = height[right];

                right--;
            }
            
        }
        return tot;
    }
}

907. Sum of Subarray Minimums

Medium

Companies:
 Amazon ✯   Microsoft ✯   Apple ✯   Bloomberg ✯   Yahoo ✯   Google   Dunzo   DE Shaw   PhonePe  

Given an array of integers arr, find the sum of min(b), where b ranges over every (contiguous) subarray of arr. Since the answer may be large, return the answer modulo 109 + 7.
 
Example 1:
Input: arr = [3,1,2,4]
Output: 17
Explanation: 
Subarrays are [3], [1], [2], [4], [3,1], [1,2], [2,4], [3,1,2], [1,2,4], [3,1,2,4]. 
Minimums are 3, 1, 2, 4, 1, 1, 2, 1, 1, 1.
Sum is 17.
Example 2:
Input: arr = [11,81,94,43,3]
Output: 444
 
Constraints:
* 1 <= arr.length <= 3 * 104
* 1 <= arr[i] <= 3 * 104

Solution:
class Solution {
    public int[] findPsee(int[] arr){
        Stack<Integer> st = new Stack<>();
        int[] psee = new int[arr.length];
        for(int i = 0;i<arr.length;i++){
            while(!st.isEmpty() && arr[st.peek()] > arr[i]){
                st.pop();
            }
            psee[i] = st.isEmpty() ? -1 : st.peek();
            st.push(i);
        }
        return psee;
    }
    public int[] findNse(int[] arr){
        Stack<Integer> st = new Stack<>();
        int[] nse = new int[arr.length];

        for(int i = arr.length-1;i>=0;i--){
            while(!st.isEmpty() && arr[st.peek()] >= arr[i]){
                st.pop();
            }
            nse[i] = st.isEmpty() ? arr.length : st.peek();
            st.push(i);
        }

        return nse;
    }
    public int sumSubarrayMins(int[] arr) {
        int len = arr.length;
        long tot = 0;
        int MOD = 1000000007;
        int[] psee = findPsee(arr);
        int[] nse  = findNse(arr);

        for(int i = 0;i<len;i++){
            int left = i - psee[i];
            int right = nse[i] - i;
            tot = (tot + (long) left * right * arr[i]) % MOD;
        }
        return (int)tot;
    }
}  2104. Sum of Subarray Ranges
Medium

Companies:
 JPMorgan ✯   Amazon ✯   Apple ✯  

Hint
You are given an integer array nums. The range of a subarray of nums is the difference between the largest and smallest element in the subarray.
Return the sum of all subarray ranges of nums.
A subarray is a contiguous non-empty sequence of elements within an array.
 
Example 1:
Input: nums = [1,2,3]
Output: 4
Explanation: The 6 subarrays of nums are the following:
[1], range = largest - smallest = 1 - 1 = 0 
[2], range = 2 - 2 = 0
[3], range = 3 - 3 = 0
[1,2], range = 2 - 1 = 1
[2,3], range = 3 - 2 = 1
[1,2,3], range = 3 - 1 = 2
So the sum of all ranges is 0 + 0 + 0 + 1 + 1 + 2 = 4.
Example 2:
Input: nums = [1,3,3]
Output: 4
Explanation: The 6 subarrays of nums are the following:
[1], range = largest - smallest = 1 - 1 = 0
[3], range = 3 - 3 = 0
[3], range = 3 - 3 = 0
[1,3], range = 3 - 1 = 2
[3,3], range = 3 - 3 = 0
[1,3,3], range = 3 - 1 = 2
So the sum of all ranges is 0 + 0 + 0 + 2 + 0 + 2 = 4.
Example 3:
Input: nums = [4,-2,-3,4,1]
Output: 59
Explanation: The sum of all subarray ranges of nums is 59.
 
Constraints:
* 1 <= nums.length <= 1000
* -109 <= nums[i] <= 109

Solution:
class Solution {
    public long sumOfMinSubArrays(int[] arr){
        Stack<Integer> st = new Stack<>();
        long sum = 0;
        for(int i = 0;i<= arr.length;i++){
            while(!st.isEmpty() && (i == arr.length || arr[st.peek()] > arr[i])){
                int ind = st.pop();
                int left = st.isEmpty() ? -1 : st.peek();
                int right = i;
                sum += (long)arr[ind] * (ind - left) * (right - ind);
            }   
            st.push(i);
        }
        return sum;
    }

    public long sumOfMaxSubArrays(int[] arr){
        Stack<Integer> st = new Stack<>();
        long sum = 0;
        for(int i = 0;i<= arr.length;i++){
            while(!st.isEmpty() && (i == arr.length || arr[st.peek()] < arr[i])){
                int ind = st.pop();
                int left = st.isEmpty() ? -1 : st.peek();
                int right = i;
                sum += (long)arr[ind] * (ind - left) * (right - ind);
            }
            st.push(i);   
        }
        return sum;
    }
    public long subArrayRanges(int[] nums) {
        
        return sumOfMaxSubArrays(nums) - sumOfMinSubArrays(nums);
    }
}


735. Asteroid Collision

Medium

Topics

Companies:
 Amazon ✯   Dunzo ✯   Flipkart ✯   Chegg ✯   Quizizz Inc. ✯   Facebook   De Shaw India   Cerner Corporation   Josh Technology Group   DoorDash   tiktok   Lyft   Microsoft   Oracle   Hotstar   Goldman Sachs  


We are given an array asteroids of integers representing asteroids in a row. The indices of the asteriod in the array represent their relative position in space.
For each asteroid, the absolute value represents its size, and the sign represents its direction (positive meaning right, negative meaning left). Each asteroid moves at the same speed.
Find out the state of the asteroids after all collisions. If two asteroids meet, the smaller one will explode. If both are the same size, both will explode. Two asteroids moving in the same direction will never meet.
 
Example 1:
Input: asteroids = [5,10,-5]
Output: [5,10]
Explanation: The 10 and -5 collide resulting in 10. The 5 and 10 never collide.
Example 2:
Input: asteroids = [8,-8]
Output: []
Explanation: The 8 and -8 collide exploding each other.
Example 3:
Input: asteroids = [10,2,-5]
Output: [10]
Explanation: The 2 and -5 collide resulting in -5. The 10 and -5 collide resulting in 10.
 
Constraints:
* 2 <= asteroids.length <= 104
* -1000 <= asteroids[i] <= 1000
* asteroids[i] != 0

Solution:

class Solution {
    public int[] asteroidCollision(int[] asteroids) {
        List<Integer> st = new ArrayList<>();
        for (int asteroid : asteroids) {
            boolean destroyed = false;
            while (!st.isEmpty() && asteroid < 0 && st.get(st.size() - 1) > 0) {
                if (st.get(st.size() - 1) < -asteroid) {
                    st.remove(st.size() - 1);
                    continue;
                }

                else if (st.get(st.size() - 1) == -asteroid)
                    st.remove(st.size() - 1);
                destroyed = true;
                break;
            }
            if (!destroyed) {
                st.add(asteroid);
            }
        }
        int[] res = new int[st.size()];
        for (int i = 0; i < st.size(); i++) {
            res[i] = st.get(i);
        }
        return res;
    }
}  84. Largest Rectangle in Histogram

Hard

Companies:
 Amazon ✯   Microsoft ✯   Adobe ✯   Facebook ✯   Uber ✯   Bloomberg   ByteDance   DoorDash  

Given an array of integers heights representing the histogram's bar height where the width of each bar is 1, return the area of the largest rectangle in the histogram.
 
Example 1:
￼
Input: heights = [2,1,5,6,2,3]
Output: 10
Explanation: The above is a histogram where width of each bar is 1.
The largest rectangle is shown in the red area, which has an area = 10 units.
Example 2:
￼
Input: heights = [2,4]
Output: 4
 
Constraints:
* 1 <= heights.length <= 105
* 0 <= heights[i] <= 104

Solution:

class Solution {
    public int largestRectangleArea(int[] heights) {
        int len = heights.length;
        int maxArea = 0;
        Stack<Integer> st = new Stack<>();
        for(int i = 0;i<len;i++){
            while(!st.isEmpty() && heights[st.peek()] > heights[i]){
                int ele = st.pop();                
                int pse = st.isEmpty() ? -1 : st.peek();
                int nse = i;
                maxArea = Math.max(maxArea,heights[ele]*(nse-pse-1));
            }
            st.push(i);
        }
        while(!st.isEmpty()){
            int ele = st.pop();            
            int nse = len;
            int pse = st.isEmpty()?-1:st.peek();
            maxArea = Math.max(maxArea,heights[ele]*(nse-pse-1));
        }
        return maxArea;
    }
}


85. Maximal Rectangle

Hard

Topics

Companies:
 Google ✯   Amazon ✯   Apple ✯  

Given a rows x cols binary matrix filled with 0's and 1's, find the largest rectangle containing only 1's and return its area.
 
Example 1:
￼
Input: matrix = [["1","0","1","0","0"],["1","0","1","1","1"],["1","1","1","1","1"],["1","0","0","1","0"]]
Output: 6
Explanation: The maximal rectangle is shown in the above picture.
Example 2:
Input: matrix = [["0"]]
Output: 0
Example 3:
Input: matrix = [["1"]]
Output: 1
 
Constraints:
* rows == matrix.length
* cols == matrix[i].length
* 1 <= row, cols <= 200
* matrix[i][j] is '0' or '1'.


class Solution {
    public int largestHistogram(int[] arr) {
        int len = arr.length;
        Stack<Integer> st = new Stack<>();
        int maxArea = 0;
        for (int i = 0; i < len; i++) {
            while (!st.isEmpty() && arr[st.peek()] > arr[i]) {
                int ele = st.pop();
                int pse = st.isEmpty() ? -1 : st.peek();
                int nse = i;
                maxArea = Math.max(maxArea, arr[ele] * (nse - pse - 1));
            }
            st.push(i);
        }
        while (!st.isEmpty()) {
            int nse = len;
            int ele = st.pop();
            int pse = st.isEmpty() ? -1 : st.peek();
            maxArea = Math.max(maxArea, arr[ele] * (nse - pse - 1));
        }
        return maxArea;
    }

    public int maximalRectangle(char[][] matrix) {
        int len = matrix[0].length;
        int bred = matrix.length;
        int maxRec = 0;
        // System.out.println("len : "+len + " bred : "+ bred);

        int[] heights = new int[len];

        for (int i = 0; i < bred; i++) {
            for (int j = 0; j < len; j++) {
                if (matrix[i][j] == '1')
                    heights[j] += 1;
                else
                    heights[j] = 0;
                
            }
            maxRec = Math.max(maxRec, largestHistogram(heights));
        }
        return maxRec;
    }
}


402. Remove K Digits

Medium

Companies:
 Amazon ✯   Microsoft ✯   Bloomberg ✯   Google ✯   Adobe ✯   Facebook   MakeMyTrip  

Given string num representing a non-negative integer num, and an integer k, return the smallest possible integer after removing k digits from num.
 
Example 1:
Input: num = "1432219", k = 3
Output: "1219"
Explanation: Remove the three digits 4, 3, and 2 to form the new number 1219 which is the smallest.
Example 2:
Input: num = "10200", k = 1
Output: "200"
Explanation: Remove the leading 1 and the number is 200. Note that the output must not contain leading zeroes.
Example 3:
Input: num = "10", k = 2
Output: "0"
Explanation: Remove all the digits from the number and it is left with nothing which is 0.
 
Constraints:
* 1 <= k <= num.length <= 105
* num consists of only digits.
* num does not have any leading zeros except for the zero itself.

Solution:
 class Solution {
    public String removeKdigits(String num, int k) {
        if(num.length() == k) return "0";

        Stack<Character> st = new Stack<>();
        
        for(char digit : num.toCharArray()){
            while(!st.isEmpty() && k>0 && st.peek() > digit){
                st.pop();
                k--;
            }
            st.push(digit);
        }
        while(k > 0 && !st.isEmpty()){
            st.pop();
            k--;
        }
        
        StringBuilder res = new StringBuilder();
        while(!st.isEmpty()){
            res.append(st.pop());
        }
        res.reverse();
        while(res.length() > 0 && res.charAt(0) == '0'){
            res.deleteCharAt(0);
        }
        return res.length() > 0 ? res.toString() : "0";
    }
}

901. Online Stock Span

Medium

Topics

Companies:
 Amazon ✯   Bloomberg ✯   Adobe ✯  

Design an algorithm that collects daily price quotes for some stock and returns the span of that stock's price for the current day.
The span of the stock's price in one day is the maximum number of consecutive days (starting from that day and going backward) for which the stock price was less than or equal to the price of that day.
* For example, if the prices of the stock in the last four days is [7,2,1,2] and the price of the stock today is 2, then the span of today is 4 because starting from today, the price of the stock was less than or equal 2 for 4 consecutive days.
* Also, if the prices of the stock in the last four days is [7,34,1,2] and the price of the stock today is 8, then the span of today is 3 because starting from today, the price of the stock was less than or equal 8 for 3 consecutive days.
Implement the StockSpanner class:
* StockSpanner() Initializes the object of the class.
* int next(int price) Returns the span of the stock's price given that today's price is price.
 
Example 1:
Input
["StockSpanner", "next", "next", "next", "next", "next", "next", "next"]
[[], [100], [80], [60], [70], [60], [75], [85]]
Output
[null, 1, 1, 1, 2, 1, 4, 6]

Explanation
StockSpanner stockSpanner = new StockSpanner();
stockSpanner.next(100); // return 1
stockSpanner.next(80);  // return 1
stockSpanner.next(60);  // return 1
stockSpanner.next(70);  // return 2
stockSpanner.next(60);  // return 1
stockSpanner.next(75);  // return 4, because the last 4 prices (including today's price of 75) were less than or equal to today's price.
stockSpanner.next(85);  // return 6
 
Constraints:
* 1 <= price <= 105
* At most 104 calls will be made to next.

Solution:
class Pair{
        int value;
        int ind;
        Pair(int ind,int value){
            this.value = value;
            this.ind = ind;
        }
    }
class StockSpanner {
    
    Stack<Pair> st;
    int ind = -1;
    public StockSpanner() {
        st = new Stack<>();
        ind = -1;
    }
    
    public int next(int price) {
        ind = ind+1;
        while(!st.isEmpty() && st.peek().value<=price){
            st.pop();
        }
        int ans = ind - (st.isEmpty()?-1:st.peek().ind);
        st.push(new Pair(ind,price));
        return ans;   
    }
}

/**
 * Your StockSpanner object will be instantiated and called as such:
 * StockSpanner obj = new StockSpanner();
 * int param_1 = obj.next(price);
 */
   239. Sliding Window Maximum

Hard

Companies:
 Amazon ✯   Akuna Capital ✯   Databricks ✯   Dropbox ✯   Expedia ✯   IBM   American Express   Intel   LinkedIn   Mathworks   Oracle   PayPal   Splunk   Tesla   Twitter   Two Sigma   Yelp   Cruise Automation   Instacart   Goldman Sachs   Quikr   Morgan Stanley   Google   Cisco   Innovaccer   HSBC   Razorpay   Samsung   Flipkart   Walmart   OYO   Soroco   Lifesight   Hughes Systique Corporation (HSC)   Microsoft   HCL Tech   MSCI   Mercer Mettl   Incedo Inc.   Virtusa   MobiKwik   Hashedin   Cognizant   Practo   Nagarro   Wadhwani AI   Salesforce   PayTM   EPAM Systems   Cashfree Payments   Accion Labs India   Byte Bonding Tech   Emerson electric co.   Uber   Facebook   Adobe   Citadel   ByteDance   Apple   Twilio   tiktok   Bloomberg   VMware   Booking.com   DoorDash   DE Shaw   Quora  


Hint
You are given an array of integers nums, there is a sliding window of size k which is moving from the very left of the array to the very right. You can only see the k numbers in the window. Each time the sliding window moves right by one position.
Return the max sliding window.
 
Example 1:
Input: nums = [1,3,-1,-3,5,3,6,7], k = 3
Output: [3,3,5,5,6,7]
Explanation: 
Window position                Max
---------------               -----
[1  3  -1] -3  5  3  6  7       3
 1 [3  -1  -3] 5  3  6  7       3
 1  3 [-1  -3  5] 3  6  7       5
 1  3  -1 [-3  5  3] 6  7       5
 1  3  -1  -3 [5  3  6] 7       6
 1  3  -1  -3  5 [3  6  7]      7
Example 2:
Input: nums = [1], k = 1
Output: [1]
 
Constraints:
* 1 <= nums.length <= 105
* -104 <= nums[i] <= 104
* 1 <= k <= nums.length


Solution:
class Solution {
    public int[] maxSlidingWindow(int[] nums, int k) {
        int len = nums.length;
        int[] res = new int[len - k + 1];
        int it = 0;
        Deque<Integer> dq = new ArrayDeque<>();
        for (int i = 0; i < len; i++) {
            if (!dq.isEmpty() && dq.peek() <= i - k) {
                dq.poll();
            }
            while (!dq.isEmpty() && nums[dq.peekLast()] < nums[i]) {
                dq.pollLast();
            }
            dq.offer(i);
            if (i >= k - 1) {
                res[it++] = nums[dq.peek()];
            }
        }
        return res;

    }
}

  The Celebrity Problem


Difficulty: Medium

A celebrity is a person who is known to all but does not know anyone at a party. A party is being organized by some people.  A square matrix mat (n*n) is used to represent people at the party such that if an element of row i and column j is set to 1 it means ith person knows jth person. You need to return the index of the celebrity in the party, if the celebrity does not exist, return -1.

Note: Follow 0-based indexing.

Examples:
Input: mat[][] = [[0 1 0], [0 0 0], [0 1 0]] 
Output: 1 
Explanation: 0th and 2nd person both know 1. Therefore, 1 is the celebrity.

Input: mat[][] = [[0 1], [1 0]] 
Output: -1 
Explanation: The two people at the party both know each other. None of them is a celebrity.

Input: mat[][] = [[0]] 
Output: 0

Constraints: 1 <= mat.size()<= 3000 0 <= mat[i][j]<= 1
Try more examples

Companies

Zoho,Flipkart,Amazon,Microsoft,Google,Fab.com,One97,United Health Group.

Solution:

class Solution {
    // Function to find if there is a celebrity in the party or not.
    public int celebrity(int mat[][]) {
        int len = mat.length;
        int top = 0,bottom = len-1;
        
        while(top < bottom){
            if(mat[top][bottom] == 1)
                top++;
            else
                bottom--;
            
        }
        
        int candidate = top;
        
        for(int i = 0;i<len;i++){
            if(i == candidate)
                continue;
            if(mat[candidate][i] == 1 || mat[i][candidate] == 0)
                return -1;
        }
        return candidate;
        
        
    }
}

                                                ### Binary Trees and Binary Search Trees  
144. Binary Tree Preorder Traversal
Solved

Companies:
 TCS ✯   Adobe ✯   Google ✯  
Given the root of a binary tree, return the preorder traversal of its nodes' values.
 
Example 1:
Input: root = [1,null,2,3]
Output: [1,2,3]
Explanation:
￼
Example 2:
Input: root = [1,2,3,4,5,null,8,null,null,6,7,9]
Output: [1,2,4,5,6,7,3,8,9]
Explanation:
￼
Example 3:
Input: root = []
Output: []
Example 4:
Input: root = [1]
Output: [1]
 
Constraints:
* The number of nodes in the tree is in the range [0, 100].
* -100 <= Node.val <= 100
 
Follow up: Recursive solution is trivial, could you do it iteratively?

Solution:

class Solution {
    public List<Integer> preOrder(TreeNode node, List<Integer> lst) {
        if (node == null)
            return lst;
        else {
            lst.add(node.val);
            preOrder(node.left,lst);
            preOrder(node.right,lst);
        }
        return lst;
    }

    public List<Integer> preorderTraversal(TreeNode root) {
        List<Integer> lst = new ArrayList<>();
        return preOrder(root,lst);
    }
}  

94. Binary Tree Inorder Traversal
Solved

Companies:
 Microsoft ✯   Snapdeal ✯   Amazon ✯   Bloomberg ✯   Facebook ✯   Goldman Sachs   Google   Oracle   Yahoo   Garena   Jane Street   Arista Networks   Apple   Adobe  

Given the root of a binary tree, return the inorder traversal of its nodes' values.
 
Example 1:
Input: root = [1,null,2,3]
Output: [1,3,2]
Explanation:
￼
Example 2:
Input: root = [1,2,3,4,5,null,8,null,null,6,7,9]
Output: [4,2,6,5,7,1,3,9,8]
Explanation:
￼
Example 3:
Input: root = []
Output: []
Example 4:
Input: root = [1]
Output: [1]
 
Constraints:
* The number of nodes in the tree is in the range [0, 100].
* -100 <= Node.val <= 100
 
Follow up: Recursive solution is trivial, could you do it iteratively?

Solution:

class Solution {
    public List<Integer> inorderTraversal(TreeNode root) {
        List<Integer> lst = new ArrayList<>();
        Stack<TreeNode> st = new Stack<>();
        TreeNode node = root;
        while(true){
            if(node != null){
                st.push(node);
                node = node.left;
            }
            else{
                if(st.isEmpty())
                    break;
                else{
                    node = st.pop();
                    lst.add(node.val);
                    node = node.right;
                }
            }
        }
        return lst;
        
    }
}    

145. Binary Tree Postorder Traversal
Solved

Companies:
 Facebook ✯   TuSimple ✯  
Given the root of a binary tree, return the postorder traversal of its nodes' values.
 
Example 1:
Input: root = [1,null,2,3]
Output: [3,2,1]
Explanation:
￼
Example 2:
Input: root = [1,2,3,4,5,null,8,null,null,6,7,9]
Output: [4,6,7,5,2,9,8,3,1]
Explanation:
￼
Example 3:
Input: root = []
Output: []
Example 4:
Input: root = [1]
Output: [1]
 
Constraints:
* The number of the nodes in the tree is in the range [0, 100].
* -100 <= Node.val <= 100
 
Follow up: Recursive solution is trivial, could you do it iteratively?

Solution:
class Solution {
    public List<Integer> postOrder(TreeNode node,List<Integer> lst){
        if(node == null)
            return lst;
        else{
            postOrder(node.left,lst);
            postOrder(node.right,lst);
            lst.add(node.val);
        }
        return lst;
    }
    public List<Integer> postorderTraversal(TreeNode root) {
        List<Integer> lst = new ArrayList<>();
        return postOrder(root,lst);
    }
}

102. Binary Tree Level Order Traversal
Solved

Medium

Companies:
 LinkedIn ✯   Amazon ✯   Microsoft ✯   Facebook ✯   Bloomberg ✯   Oracle   Google   ServiceNow   Apple  

Hint
Given the root of a binary tree, return the level order traversal of its nodes' values. (i.e., from left to right, level by level).
 
Example 1:
￼
Input: root = [3,9,20,null,null,15,7]
Output: [[3],[9,20],[15,7]]
Example 2:
Input: root = [1]
Output: [[1]]
Example 3:
Input: root = []
Output: []
 
Constraints:
* The number of nodes in the tree is in the range [0, 2000].
* -1000 <= Node.val <= 1000

Solution:
class Solution {
    public List<List<Integer>> levelOrder(TreeNode root) {
        Queue<TreeNode> que = new LinkedList<>();
        List<List<Integer>> retLst = new LinkedList<>();
        if(root == null)
            return retLst;
        else{
            que.offer(root);
            while(!que.isEmpty()){
                List<Integer> lst = new ArrayList<>();
                int len = que.size();
                for(int i = 0;i<len;i++){
                    if(que.peek().left != null) que.offer(que.peek().left);
                    if(que.peek().right != null) que.offer(que.peek().right);
                    lst.add(que.poll().val);
                }
                retLst.add(lst);
            }
        }
        return retLst;
        
    }
}
 
104. Maximum Depth of Binary Tree

Companies:
 LinkedIn ✯   Amazon ✯   Spotify ✯   Google ✯   Microsoft ✯   Bloomberg   Apple   Facebook  

Given the root of a binary tree, return its maximum depth.
A binary tree's maximum depth is the number of nodes along the longest path from the root node down to the farthest leaf node.
 
Example 1:
￼
Input: root = [3,9,20,null,null,15,7]
Output: 3
Example 2:
Input: root = [1,null,2]
Output: 2
 
Constraints:
* The number of nodes in the tree is in the range [0, 104].
* -100 <= Node.val <= 100


Solution:
class Solution {
    public int maxDepth(TreeNode root) {
        if(root == null)
            return 0;
        int depth = 0;
        Queue<TreeNode> que = new LinkedList<>();
        que.offer(root);
        while(!que.isEmpty()){
            int len = que.size();
            for(int i =0;i<len;i++){
                TreeNode node = que.poll();
                if(node.left != null)
                    que.offer(node.left);
                if(node.right != null)
                    que.offer(node.right);
            }
            depth++;
        }
        return depth;  
    }
}
 

110. Balanced Binary Tree
Solved

Companies:
 Amazon ✯   Spotify ✯   Facebook ✯   Google ✯   Adobe ✯  
Given a binary tree, determine if it is height-balanced.

Example 1:


Input: root = [3,9,20,null,null,15,7]
Output: true
Example 2:


Input: root = [1,2,2,3,3,null,null,4,4]
Output: false
Example 3:

Input: root = []
Output: true
 

Constraints:

The number of nodes in the tree is in the range [0, 5000].
-104 <= Node.val <= 104

Solution:
class Solution {
    public int checkForBalanced(TreeNode root){
        if(root == null)
            return 0;
        int left = checkForBalanced(root.left);
        if(left == -1) return -1;
        int right = checkForBalanced(root.right);
        if(right == -1) return -1;
        if(Math.abs(left-right) > 1) return -1;
        else
            return Math.max(left,right)+1;

    }
    public boolean isBalanced(TreeNode root) {
        return checkForBalanced(root) != -1;
    }
}


[543. Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/)
Solved

Companies:
 Facebook ✯   Amazon ✯   Bloomberg ✯   Google ✯   Microsoft ✯   Apple  

Given the root of a binary tree, return the length of the diameter of the tree.

The diameter of a binary tree is the length of the longest path between any two nodes in a tree. This path may or may not pass through the root.

The length of a path between two nodes is represented by the number of edges between them.

Example 1:


Input: root = [1,2,3,4,5]
Output: 3
Explanation: 3 is the length of the path [4,2,1,3] or [5,2,1,3].
Example 2:

Input: root = [1,2]
Output: 1
 

Constraints:

The number of nodes in the tree is in the range [1, 104].
-100 <= Node.val <= 100

Solution:
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public int diameterOfBinaryTree(TreeNode root) {
        int[] dia = new int[1];
        height(root,dia);
        return dia[0];
    }
    public int height(TreeNode node,int[] dia){
        if(node == null)
            return 0;
        int left = height(node.left,dia);
        int right = height(node.right,dia);
        dia[0] = Math.max(left+right,dia[0]);
        return 1+(Math.max(left,right));
    }
}


[124. Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/)
Solved
Hard
Companies:
 DoorDash ✯   Amazon ✯   Facebook ✯   Microsoft ✯   Google ✯   ByteDance   tiktok   Oracle   Snapchat   Bloomberg   Adobe   Twitter   Twilio   Sprinklr   TuSimple  

A path in a binary tree is a sequence of nodes where each pair of adjacent nodes in the sequence has an edge connecting them. A node can only appear in the sequence at most once. Note that the path does not need to pass through the root.

The path sum of a path is the sum of the node's values in the path.

Given the root of a binary tree, return the maximum path sum of any non-empty path.

Example 1:


Input: root = [1,2,3]
Output: 6
Explanation: The optimal path is 2 -> 1 -> 3 with a path sum of 2 + 1 + 3 = 6.
Example 2:


Input: root = [-10,9,20,null,null,15,7]
Output: 42
Explanation: The optimal path is 15 -> 20 -> 7 with a path sum of 15 + 20 + 7 = 42.
 

Constraints:

The number of nodes in the tree is in the range [1, 3 * 104].
-1000 <= Node.val <= 1000

Solution:
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public int maxPathSum(TreeNode root) {
        int[] maxArr = new int[1];
        maxArr[0] = Integer.MIN_VALUE;
        maxWeight(root,maxArr);
        return maxArr[0];
        
    }
    public int maxWeight(TreeNode node,int[] arr){
        if(node == null)
            return 0;
        int left = Math.max(0,maxWeight(node.left,arr));
        int right = Math.max(0,maxWeight(node.right,arr));
        arr[0] = Math.max(left+right+node.val,arr[0]);
        return Math.max(left,right)+node.val;
    }
}

[100. Same Tree](https://leetcode.com/problems/same-tree/)
Solved
Companies:
 LinkedIn ✯   Amazon ✯   Google ✯   Apple ✯   Facebook ✯   Bloomberg  

Given the roots of two binary trees p and q, write a function to check if they are the same or not.

Two binary trees are considered the same if they are structurally identical, and the nodes have the same value.

 

Example 1:


Input: p = [1,2,3], q = [1,2,3]
Output: true
Example 2:


Input: p = [1,2], q = [1,null,2]
Output: false
Example 3:


Input: p = [1,2,1], q = [1,1,2]
Output: false
 

Constraints:

The number of nodes in both trees is in the range [0, 100].
-104 <= Node.val <= 104

Solution:
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public boolean isSameTree(TreeNode p, TreeNode q) {

     if(p == null || q == null)
        return p == q;
    
    return(p.val == q.val) &&(isSameTree(p.left,q.left)) && (isSameTree(p.right,q.right));
        
    }
}

[103. Binary Tree Zigzag Level Order Traversal](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/)
Solved
Medium

Companies:
 Amazon ✯   Facebook ✯   Microsoft ✯   Bloomberg ✯   Google ✯   Apple   LinkedIn   Oracle   Adobe  

Given the root of a binary tree, return the zigzag level order traversal of its nodes' values. (i.e., from left to right, then right to left for the next level and alternate between).

 

Example 1:


Input: root = [3,9,20,null,null,15,7]
Output: [[3],[20,9],[15,7]]
Example 2:

Input: root = [1]
Output: [[1]]
Example 3:

Input: root = []
Output: []
 

Constraints:

The number of nodes in the tree is in the range [0, 2000].
-100 <= Node.val <= 100

Solution:
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public List<List<Integer>> zigzagLevelOrder(TreeNode root) {
        List<List<Integer>> ret = new ArrayList<>();
        if(root == null)
            return ret;
        Queue<TreeNode> que = new LinkedList<>();
        que.offer(root);
        boolean leftToRight = true;
        while(!que.isEmpty()){
            LinkedList<Integer> nodes = new LinkedList<>();
            
            int len = que.size();
            for(int i = 0;i<len;i++){
                TreeNode node = que.poll();

                if(leftToRight)
                    nodes.addLast(node.val);
                else
                    nodes.addFirst(node.val);

                if(node.left != null)
                    que.offer(node.left);

                if(node.right != null)
                    que.offer(node.right);
                
            }
            ret.add(nodes);
            leftToRight = !leftToRight;
        }
        return ret;
    }
}

[987. Vertical Order Traversal of a Binary Tree](https://leetcode.com/problems/vertical-order-traversal-of-a-binary-tree/)
Solved
Hard
Companies:
 Facebook ✯   Amazon ✯   Bloomberg ✯   Microsoft ✯   Uber ✯  

Given the root of a binary tree, calculate the vertical order traversal of the binary tree.

For each node at position (row, col), its left and right children will be at positions (row + 1, col - 1) and (row + 1, col + 1) respectively. The root of the tree is at (0, 0).

The vertical order traversal of a binary tree is a list of top-to-bottom orderings for each column index starting from the leftmost column and ending on the rightmost column. There may be multiple nodes in the same row and same column. In such a case, sort these nodes by their values.

Return the vertical order traversal of the binary tree.

 

Example 1:


Input: root = [3,9,20,null,null,15,7]
Output: [[9],[3,15],[20],[7]]
Explanation:
Column -1: Only node 9 is in this column.
Column 0: Nodes 3 and 15 are in this column in that order from top to bottom.
Column 1: Only node 20 is in this column.
Column 2: Only node 7 is in this column.
Example 2:


Input: root = [1,2,3,4,5,6,7]
Output: [[4],[2],[1,5,6],[3],[7]]
Explanation:
Column -2: Only node 4 is in this column.
Column -1: Only node 2 is in this column.
Column 0: Nodes 1, 5, and 6 are in this column.
          1 is at the top, so it comes first.
          5 and 6 are at the same position (2, 0), so we order them by their value, 5 before 6.
Column 1: Only node 3 is in this column.
Column 2: Only node 7 is in this column.
Example 3:


Input: root = [1,2,3,4,6,5,7]
Output: [[4],[2],[1,5,6],[3],[7]]
Explanation:
This case is the exact same as example 2, but with nodes 5 and 6 swapped.
Note that the solution remains the same since 5 and 6 are in the same location and should be ordered by their values.
 

Constraints:

The number of nodes in the tree is in the range [1, 1000].
0 <= Node.val <= 1000

Solution:
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Tuple{
    TreeNode node;
    int row;
    int col;

    public Tuple(TreeNode node,int row,int col){
        this.node = node;
        this.row = row;
        this.col = col;
    }
}
class Solution {
    public List<List<Integer>> verticalTraversal(TreeNode root) {
        TreeMap<Integer,TreeMap<Integer,PriorityQueue<Integer>>> map = new TreeMap<>();
        //  vertical    level     List of nodes

        Queue<Tuple> q = new LinkedList<>();
        q.offer(new Tuple(root,0,0));
        while(!q.isEmpty()){
            Tuple tup = q.poll();
            TreeNode node = tup.node;
            int row = tup.row;
            int col = tup.col;

            if(!map.containsKey(row))
                map.put(row,new TreeMap<>());
            if(!map.get(row).containsKey(col))
                map.get(row).put(col,new PriorityQueue<>());
            map.get(row).get(col).offer(node.val);
            if(node.left != null)
                q.offer(new Tuple(node.left,row-1,col+1));
            if(node.right != null)
                q.offer(new Tuple(node.right,row+1,col+1));
        }
        List<List<Integer>> lst = new ArrayList<>();
        for(TreeMap<Integer,PriorityQueue<Integer>> levels : map.values()){
            lst.add(new ArrayList<>());
            for(PriorityQueue<Integer> nodes : levels.values()){
                while(!nodes.isEmpty()){
                    lst.get(lst.size()-1).add(nodes.poll());
                }
            }
        }
        return lst;
    }
}


Tree Boundary Traversal

Difficulty: Medium

Given a Binary Tree, find its Boundary Traversal. The traversal should be in the following order: 

Left Boundary: This includes all the nodes on the path from the root to the leftmost leaf node. You must prefer the left child over the right child when traversing. Do not include leaf nodes in this section.

Leaf Nodes: All leaf nodes, in left-to-right order, that are not part of the left or right boundary.

Reverse Right Boundary: This includes all the nodes on the path from the rightmost leaf node to the root, traversed in reverse order. You must prefer the right child over the left child when traversing. Do not include the root in this section if it was already included in the left boundary.

Note: If the root doesn't have a left subtree or right subtree, then the root itself is the left or right boundary. 

Examples:

Input: root[] = [1, 2, 3, 4, 5, 6, 7, N, N, 8, 9, N, N, N, N]
Output: [1, 2, 4, 8, 9, 6, 7, 3]
Explanation:

Input: root[] = [1, 2, N, 4, 9, 6, 5, N, 3, N, N, N, N 7, 8]
Output: [1, 2, 4, 6, 5, 7, 8]
Explanation:












As the root doesn't have a right subtree, the right boundary is not included in the traversal.
Input: root[] = [1, N, 2, N, 3, N, 4, N, N] 
    1
     \
      2
       \
        3
         \
          4

Output: [1, 4, 3, 2]
Explanation:
Left boundary: [1] (as there is no left subtree)
Leaf nodes: [4]
Right boundary: [3, 2] (in reverse order)
Final traversal: [1, 4, 3, 2]
Constraints:
1 ≤ number of nodes ≤ 105
1 ≤ node->data ≤ 105

Company Tags
[Flipkart][Morgan Stanley][Accolite][Amazon][Microsoft][OYO Rooms][Samsung][Snapdeal][FactSet][Hike][Payu][Kritikal Solutions]

class Solution {
    public static boolean isLeaf(Node node){
        return node.left == null && node.right == null;
    }
    public static void addRight(Node node,ArrayList<Integer> lst){
        Stack<Integer> st = new Stack<>();
        while(node != null){
            if(!isLeaf(node)) st.push(node.data);
            node = (node.right != null) ? node.right : node.left;
        }
        while(!st.isEmpty()){
            lst.add(st.pop());
        }
        
    }
    public static void addLeafs(Node node,ArrayList<Integer> lst){
        if(node == null) return;
        if(isLeaf(node)){
            lst.add(node.data);
            return;
        }
        addLeafs(node.left,lst);
        addLeafs(node.right,lst);
        
    }
    public static void addLeft(Node node,ArrayList<Integer> lst){
        while(node != null){
            if(!isLeaf(node)) lst.add(node.data);
            node = (node.left != null) ? node.left : node.right;
        }
        
    }
    ArrayList<Integer> boundaryTraversal(Node node) {
        ArrayList<Integer> lst = new ArrayList<>();
        if(node == null)
            return lst;
        if(!isLeaf(node))
            lst.add(node.data);
            
        addLeft(node.left,lst);
        addLeafs(node,lst);
        addRight(node.right,lst);
        return lst;
    }
}


Top View of Binary Tree

Difficulty: Medium
You are given a binary tree, and your task is to return its top view. The top view of a binary tree is the set of nodes visible when the tree is viewed from the top.

Note: 

Return the nodes from the leftmost node to the rightmost node.
If two nodes are at the same position (horizontal distance) and are outside the shadow of the tree, consider the leftmost node only. 
Examples:

Input: root[] = [1, 2, 3] 
 
Output: [2, 1, 3]
Input: root[] = [10, 20, 30, 40, 60, 90, 100]
 
Output: [40, 20, 10, 30, 100]
Explaination: The root 10 is visible.
On the left, 40 is the leftmost node and visible, followed by 20.
On the right, 30 and 100 are visible. Thus, the top view is 40 20 10 30 100.
Input: root[] = [1, 2, 3, N, 4, N, N, N, 5, N, 6]
       1
     /   \
    2     3
     \   
      4
       \
        5
         \
          6
Output: [2, 1, 3, 6]
Explaination: Node 1 is the root and visible.
Node 2 is the left child and visible from the left side.
Node 3 is the right child and visible from the right side.
Nodes 4, 5, and 6 are vertically aligned, but only the lowest node 6 is visible from the top view. Thus, the top view is 2 1 3 6.
Constraints:
1 ≤ number of nodes ≤ 105
1 ≤ node->data ≤ 105

Company Tags
[Paytm][Ola Cabs][Walmart]

Solution:

class Pair{
    int level;
    Node node;
    public Pair(Node node,int level){
        this.level = level;
        this.node = node;
    }
}
class Solution {
    
    // Function to return a list of nodes visible from the top view
    // from left to right in Binary Tree.
    static ArrayList<Integer> topView(Node root) {
        ArrayList<Integer> ans = new ArrayList<Integer>();
        Map<Integer,Integer> map = new TreeMap<>();
        Queue<Pair> que = new LinkedList<>();
        que.offer(new Pair(root,0));
        while(!que.isEmpty()){
            Pair pair = que.poll();
            int level =  pair.level;
            Node node = pair.node;
            if(map.get(level) == null)
                map.put(level,node.data);
            if(node.left != null)
                que.offer(new Pair(node.left,level-1));
            if(node.right != null)
                que.offer(new Pair(node.right,level+1));
            
        }
        for(Map.Entry<Integer,Integer> entry : map.entrySet())
            ans.add(entry.getValue());
        return ans;
    }
}


 [199. Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view/)
Solved
Medium

Companies:
 Facebook ✯   Amazon ✯   Bloomberg ✯   Qualtrics ✯   Oracle ✯   Apple   Uber   Microsoft   DoorDash  

Given the root of a binary tree, imagine yourself standing on the right side of it, return the values of the nodes you can see ordered from top to bottom.

Example 1:

Input: root = [1,2,3,null,5,null,4]

Output: [1,3,4]

Explanation:



Example 2:

Input: root = [1,2,3,4,null,null,null,5]

Output: [1,3,4,5]

Explanation:



Example 3:

Input: root = [1,null,3]

Output: [1,3]

Example 4:

Input: root = []

Output: []

Constraints:

The number of nodes in the tree is in the range [0, 100].
-100 <= Node.val <= 100

Solution:

class Solution {
    public List<Integer> rightSideView(TreeNode root) {
        List<Integer> lst = new ArrayList<>();
        rightSideTraverse(root,lst,0);
        return lst;
    }
    public void rightSideTraverse(TreeNode root,List<Integer> lst,int level){
        if(root == null)
            return;
            
        if(lst.size() == level)
            lst.add(root.val);
        
        rightSideTraverse(root.right,lst,level+1);
        rightSideTraverse(root.left,lst,level+1);
    }
}

[101. Symmetric Tree](https://leetcode.com/problems/symmetric-tree/)
Solved

Companies:
 Facebook ✯   Amazon ✯   LinkedIn ✯   Google ✯   Microsoft ✯   Bloomberg   Uber   Adobe  

Given the root of a binary tree, check whether it is a mirror of itself (i.e., symmetric around its center).

Example 1:

Input: root = [1,2,2,3,4,4,3]
Output: true
Example 2:


Input: root = [1,2,2,null,3,null,3]
Output: false
 

Constraints:

The number of nodes in the tree is in the range [1, 1000].
-100 <= Node.val <= 100
 

Follow up: Could you solve it both recursively and iteratively?

Solution:
class Solution {
    public boolean isSymmetric(TreeNode root) {
        return (root == null || isSymmetricCheck(root.left,root.right));
    }

    public boolean isSymmetricCheck(TreeNode leftNode,TreeNode rightNode){
        if(leftNode == null || rightNode == null)
            return leftNode == rightNode;
        if(leftNode.val != rightNode.val)
            return false;
        return isSymmetricCheck(leftNode.left,rightNode.right) 
        && isSymmetricCheck(leftNode.right,rightNode.left);
    }
}


Root to Leaf Paths
Difficulty: Medium
Given a Binary Tree, you need to find all the possible paths from the root node to all the leaf nodes of the binary tree.

Note: The paths should be returned such that paths from the left subtree of any node are listed first, followed by paths from the right subtree.

Examples:

Input: root[] = [1, 2, 3, 4, 5]
ex-3
Output: [[1, 2, 4], [1, 2, 5], [1, 3]] 
Explanation: All possible paths: 1->2->4, 1->2->5 and 1->3
Input: root[] = [1, 2, 3]
       1
    /     \
   2       3
Output: [[1, 2], [1, 3]] 
Explanation: All possible paths: 1->2 and 1->3
Input: root[] = [10, 20, 30, 40, 60]
         10
       /    \
      20    30
     /  \
    40   60
Output: [[10, 20, 40], [10, 20, 60], [10, 30]]
Explanation: All possible paths: 10->20 ->40, 10->20->60 and 10->30
Constraints:
1<=number of nodes<=104
1<=node->data<=104

Company Tags
[Paytm][Amazon]

class Solution {
    public static ArrayList<ArrayList<Integer>> Paths(Node root) {
       ArrayList<ArrayList<Integer>> res = new ArrayList<>();
       ArrayList<Integer> curr = new ArrayList<>();
       findAllPaths(res,root,curr);
       return res;
    }
    
    public static void findAllPaths(ArrayList<ArrayList<Integer>> res,Node root,ArrayList<Integer> curr){
        if(root == null)
            return;
        curr.add(root.data);
        if(root.left == null && root.right == null)
            res.add(new ArrayList<>(curr));
        else{
            findAllPaths(res,root.left,curr);
            findAllPaths(res,root.right,curr);
        }
        curr.remove(curr.size()-1);
    }
}

[236. Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/)
Solved
Medium

Companies:
 Flipkart ✯   Facebook ✯   Amazon ✯   LinkedIn ✯   Microsoft ✯   Google   Oracle   Sumologic   Karat   Apple  

Given a binary tree, find the lowest common ancestor (LCA) of two given nodes in the tree.

According to the [definition of LCA on Wikipedia](https://en.wikipedia.org/wiki/Lowest_common_ancestor): “The lowest common ancestor is defined between two nodes p and q as the lowest node in T that has both p and q as descendants (where we allow a node to be a descendant of itself).”

Example 1:

Input: root = [3,5,1,6,2,0,8,null,null,7,4], p = 5, q = 1
Output: 3
Explanation: The LCA of nodes 5 and 1 is 3.
Example 2:


Input: root = [3,5,1,6,2,0,8,null,null,7,4], p = 5, q = 4
Output: 5
Explanation: The LCA of nodes 5 and 4 is 5, since a node can be a descendant of itself according to the LCA definition.
Example 3:

Input: root = [1,2], p = 1, q = 2
Output: 1
 

Constraints:

The number of nodes in the tree is in the range [2, 105].
-109 <= Node.val <= 109
All Node.val are unique.
p != q
p and q will exist in the tree.


Solution:
class Solution {
    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {

        if(root == null || root == p || root == q)
            return root;

        TreeNode left =  lowestCommonAncestor(root.left,p,q);
        TreeNode right = lowestCommonAncestor(root.right,p,q);

        if(left == null)
            return right;
        else if(right == null)
            return left;
        else 
            return root;
        
    }
}


Children Sum in a Binary Tree
Difficulty: Medium

Given a binary tree having n nodes. Check whether all of its nodes have a value equal to the sum of their child nodes. Return 1 if all the nodes in the tree satisfy the given properties, else it returns 0. For every node, the data value must be equal to the sum of the data values in the left and right children. Consider the data value 0 for a NULL child. Also, leaves are considered to follow the property.

Examples:

Input:
Binary tree
       35
      /  \
     20   15
    / \   / \
   15  5 10  5

Output: 1
Explanation: 
Here, every node is sum of its left and right child.
Input:
Binary tree
       1
     /   \
    4     3
   /  
  5    
Output: 0
Explanation: 
Here, 1 is the root node and 4, 3 are its child nodes. 4 + 3 = 7 which is not equal to the value of root node. Hence, this tree does not satisfy the given condition.
Input:
Binary tree
       10
      /  \
     4    6
    / \  / \
   1   3 2  4

Output: 1
Explanation: 
Here, every node is a sum of its left and right child.
Constraints:
1 <= number of nodes <= 105
0 <= node->data <= 105

Company Tags
[Intuit]

Solution:
class Solution
{
    //Function to check whether all nodes of a tree have the value 
    //equal to the sum of their child nodes.
    public static int isSumProperty(Node root)
    {
        if(root == null)
            return 1;
        if(root.left == null && root.right == null)
            return 1;
            
        int left = root.left != null ? root.left.data : 0;
        int right = root.right != null ? root.right.data : 0;
        
        if(root.data == left+right && isSumProperty(root.left) == 1 && isSumProperty(root.right) == 1)
            return 1;
        else
            return 0;
        
    }
}

[662. Maximum Width of Binary Tree](https://leetcode.com/problems/maximum-width-of-binary-tree/)
Solved
Medium
Companies:
 Amazon ✯   Google ✯   Microsoft ✯   Facebook ✯   Bloomberg ✯  
Given the root of a binary tree, return the maximum width of the given tree.

The maximum width of a tree is the maximum width among all levels.

The width of one level is defined as the length between the end-nodes (the leftmost and rightmost non-null nodes), where the null nodes between the end-nodes that would be present in a complete binary tree extending down to that level are also counted into the length calculation.

It is guaranteed that the answer will in the range of a 32-bit signed integer.

 

Example 1:


Input: root = [1,3,2,5,3,null,9]
Output: 4
Explanation: The maximum width exists in the third level with length 4 (5,3,null,9).
Example 2:


Input: root = [1,3,2,5,null,null,9,6,null,7]
Output: 7
Explanation: The maximum width exists in the fourth level with length 7 (6,null,null,null,null,null,7).
Example 3:


Input: root = [1,3,2,5]
Output: 2
Explanation: The maximum width exists in the second level with length 2 (3,2).
 

Constraints:

The number of nodes in the tree is in the range [1, 3000].
-100 <= Node.val <= 100

/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Pair{
    int level;
    TreeNode node;
    public Pair(TreeNode node,int level){
        this.level = level;
        this.node = node;
    }
}
class Solution {
    public int widthOfBinaryTree(TreeNode root) {
        if(root == null)
            return 0;

        Queue<Pair> que = new LinkedList<>();
        int ans = 0;
        que.offer(new Pair(root,0));
        while(!que.isEmpty()){
           
            int size = que.size();
            int min =  que.peek().level;
            int first = 0,last = 0;
            for(int i = 0;i<size;i++){
                Pair pair =  que.poll();
                TreeNode node = pair.node;
                int currId = pair.level-min;

                if(i == 0)
                    first = currId;
                if(i == size-1)
                    last = currId;
                if(node.left != null)
                    que.offer(new Pair(node.left,2*currId+1));
                if(node.right != null)
                    que.offer(new Pair(node.right,2*currId+2));

            }
            ans = Math.max(ans,last - first + 1);
        }
        return ans;
    }
}

[136. Single Number](https://leetcode.com/problems/single-number/)
Solved
Topics
Companies:

Hint
Given a non-empty array of integers nums, every element appears twice except for one. Find that single one.

You must implement a solution with a linear runtime complexity and use only constant extra space.

 

Example 1:

Input: nums = [2,2,1]

Output: 1

Example 2:

Input: nums = [4,1,2,1,2]

Output: 4

Example 3:

Input: nums = [1]

Output: 1

 

Constraints:

1 <= nums.length <= 3 * 104
-3 * 104 <= nums[i] <= 3 * 104
Each element in the array appears twice except for one element which appears only once.

class Solution {
    public int singleNumber(int[] nums) {
        int result = 0;
        for(int num : nums)
            result ^= num;
        return result;
    }
}

[863. All Nodes Distance K in Binary Tree](https://leetcode.com/problems/all-nodes-distance-k-in-binary-tree/)
Solved
Medium
Topics
Companies:
 Amazon ✯   Google ✯   Facebook ✯   Microsoft ✯   Flipkart ✯   Samsung   PayTM   Uber   Apple   Goldman Sachs   Naukri   Tower Research Capital   Morgan Stanley   Twilio   Drawinbox   Nutanix   Byjus   Flash Tech   Josh Technologies  
Given the root of a binary tree, the value of a target node target, and an integer k, return an array of the values of all nodes that have a distance k from the target node.

You can return the answer in any order.

 

Example 1:


Input: root = [3,5,1,6,2,0,8,null,null,7,4], target = 5, k = 2
Output: [7,4,1]
Explanation: The nodes that are a distance 2 from the target node (with value 5) have values 7, 4, and 1.
Example 2:

Input: root = [1], target = 1, k = 3
Output: []
 

Constraints:

The number of nodes in the tree is in the range [1, 500].
0 <= Node.val <= 500
All the values Node.val are unique.
target is the value of one of the nodes in the tree.
0 <= k <= 1000

Solution:
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode(int x) { val = x; }
 * }
 */
class Solution {
    public void parentTrack(Map<TreeNode,TreeNode> parentTrac,TreeNode root){
        Queue<TreeNode> que = new LinkedList<>();
        que.offer(root);
        while(!que.isEmpty()){
            TreeNode node =  que.poll();
            if(node.left != null){
                parentTrac.put(node.left,node);
                que.offer(node.left);
            }
            if(node.right != null){
                parentTrac.put(node.right,node);
                que.offer(node.right);
            }
        }

    }
    public List<Integer> distanceK(TreeNode root, TreeNode target, int k) {
        Map<TreeNode,TreeNode> parentTrac = new HashMap<>();

        parentTrack(parentTrac,root);

        Map<TreeNode,Boolean> vis = new HashMap<>();
        int curr = 0;
        vis.put(target,true);
        Queue<TreeNode> que = new LinkedList<>();
        que.offer(target);
        while(!que.isEmpty()){
            int size = que.size();
            
            if(curr == k)
                break;
            curr++;
            for(int i = 0;i<size;i++){
                TreeNode node = que.poll();
                if(node.left != null && vis.get(node.left) == null){
                    que.offer(node.left);
                    vis.put(node.left,true);

                }
                if(node.right != null && vis.get(node.right) == null){
                    que.offer(node.right);
                    vis.put(node.right,true);
                    
                }
                if(parentTrac.get(node) != null && vis.get(parentTrac.get(node)) == null){
                    que.offer(parentTrac.get(node));
                    vis.put(parentTrac.get(node),true);
                    
                }
            }
        }
        List<Integer> res = new ArrayList<>();
        while(!que.isEmpty()){
            TreeNode node =  que.poll();
            res.add(node.val);
        }
        return res;
    }
}

[2385. Amount of Time for Binary Tree to Be Infected](https://leetcode.com/problems/amount-of-time-for-binary-tree-to-be-infected/)
Solved
Medium

Companies:
 Amazon ✯   Bloomberg ✯   Adobe ✯   Apple ✯   PayPal ✯   Microsoft   ShareChat  
Hint
You are given the root of a binary tree with unique values, and an integer start. At minute 0, an infection starts from the node with value start.

Each minute, a node becomes infected if:

The node is currently uninfected.
The node is adjacent to an infected node.
Return the number of minutes needed for the entire tree to be infected.

 

Example 1:


Input: root = [1,5,3,null,4,10,6,9,2], start = 3
Output: 4
Explanation: The following nodes are infected during:
- Minute 0: Node 3
- Minute 1: Nodes 1, 10 and 6
- Minute 2: Node 5
- Minute 3: Node 4
- Minute 4: Nodes 9 and 2
It takes 4 minutes for the whole tree to be infected so we return 4.
Example 2:


Input: root = [1], start = 1
Output: 0
Explanation: At minute 0, the only node in the tree is infected so we return 0.
 

Constraints:

The number of nodes in the tree is in the range [1, 105].
1 <= Node.val <= 105
Each node has a unique value.
A node with a value of start exists in the tree.

Solution:
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 * int val;
 * TreeNode left;
 * TreeNode right;
 * TreeNode() {}
 * TreeNode(int val) { this.val = val; }
 * TreeNode(int val, TreeNode left, TreeNode right) {
 * this.val = val;
 * this.left = left;
 * this.right = right;
 * }
 * }
 */
class Solution {
    public TreeNode mapToParent(Map<TreeNode,TreeNode> parentMaping, int start,TreeNode root){
        Queue<TreeNode> que = new LinkedList<>();
        que.offer(root);
        TreeNode res = new TreeNode();
        while(!que.isEmpty()){
            int size = que.size();
            for(int i = 0;i<size;i++){
                TreeNode node = que.poll();
                if(node.val == start)
                    res = node;
                if(node.left != null){
                    parentMaping.put(node.left,node);
                    que.offer(node.left);
                }
                if(node.right != null){
                    parentMaping.put(node.right,node);
                    que.offer(node.right);
                }
            }
        }
        return res;
    }

    public int amountOfTime(TreeNode root, int start) {
        Map<TreeNode, TreeNode> parentMaping = new HashMap<>();
        TreeNode target = mapToParent(parentMaping,start,root);

        Map<TreeNode,Boolean> vis = new HashMap<>();
        Queue<TreeNode> que = new LinkedList<>();
        que.offer(target);
        vis.put(target,true);
        int max = 0;
        
        while(!que.isEmpty()){
            int size = que.size();
            int flag = 0;
            for(int i = 0;i<size;i++){
                TreeNode node =  que.poll();
                if(node.left != null && vis.get(node.left) == null){
                    flag = 1;
                    vis.put(node.left,true);
                    que.offer(node.left);
                }

                if(node.right != null && vis.get(node.right) == null){
                    flag = 1;
                    vis.put(node.right,true);
                    que.offer(node.right);
                }
                
                if(parentMaping.get(node) != null && vis.get(parentMaping.get(node)) == null){
                    flag = 1;
                    vis.put(parentMaping.get(node),true);
                    que.offer(parentMaping.get(node));
                }
            }
            if(flag == 1)
                max++;
        }
        return max;
    }
}

[222. Count Complete Tree Nodes](https://leetcode.com/problems/count-complete-tree-nodes/)
Solved

Companies:
 Google ✯   Amazon ✯   tiktok ✯  

Given the root of a complete binary tree, return the number of the nodes in the tree.

According to [Wikipedia](http://en.wikipedia.org/wiki/Binary_tree#Types_of_binary_trees), every level, except possibly the last, is completely filled in a complete binary tree, and all nodes in the last level are as far left as possible. It can have between 1 and 2h nodes inclusive at the last level h.

Design an algorithm that runs in less than O(n) time complexity.

 

Example 1:


Input: root = [1,2,3,4,5,6]
Output: 6
Example 2:

Input: root = []
Output: 0
Example 3:

Input: root = [1]
Output: 1
 

Constraints:

The number of nodes in the tree is in the range [0, 5 * 104].
0 <= Node.val <= 5 * 104
The tree is guaranteed to be complete.

Solution:
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public int getLeftHeight(TreeNode root){
        int count = 0;
        while(root.left != null){
            count++;
            root = root.left;
        }
        return count;
    }

    public int getRightHeight(TreeNode root){
        int count = 0;
        while(root.right != null){
            count++;
            root = root.right;
        }
        return count;
    }

    public int countNodes(TreeNode root) {
        if(root == null)
            return 0;
        int leftH = getLeftHeight(root);
        int rightH = getRightHeight(root);

        if(leftH == rightH)
            return (2<<leftH)-1;
        else
            return(countNodes(root.left) + countNodes(root.right) + 1);

        
    }
}

[105. Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/)
Solved
Medium
Companies:
 Microsoft ✯   Bloomberg ✯   Google ✯   Amazon ✯   Uber ✯   ByteDance  
Given two integer arrays preorder and inorder where preorder is the preorder traversal of a binary tree and inorder is the inorder traversal of the same tree, construct and return the binary tree.

 

Example 1:


Input: preorder = [3,9,20,15,7], inorder = [9,3,15,20,7]
Output: [3,9,20,null,null,15,7]
Example 2:

Input: preorder = [-1], inorder = [-1]
Output: [-1]
 

Constraints:

1 <= preorder.length <= 3000
inorder.length == preorder.length
-3000 <= preorder[i], inorder[i] <= 3000
preorder and inorder consist of unique values.
Each value of inorder also appears in preorder.
preorder is guaranteed to be the preorder traversal of the tree.
inorder is guaranteed to be the inorder traversal of the tree.


Solution:
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public TreeNode buildTreeNow(int[] preorder,int preStart,int preEnd, int[] inorder,
            int inStart,int inEnd,Map<Integer,Integer> inMap){
                if(preStart > preEnd || inStart > inEnd)
                    return null;

                TreeNode root = new TreeNode(preorder[preStart]);
                int inRoot =  inMap.get(root.val);
                int numsLeft = inRoot-inStart;

                root.left = buildTreeNow(preorder,preStart+1,preStart+numsLeft,
                                            inorder,inStart, inRoot-1,inMap);
                
                root.right = buildTreeNow(preorder,preStart+numsLeft+1,preEnd,inorder,inRoot+1,inEnd,inMap);

                return root;

    }
    public TreeNode buildTree(int[] preorder, int[] inorder) {
        Map<Integer,Integer> inMap = new HashMap<>();
        for(int i = 0;i<inorder.length;i++){
            inMap.put(inorder[i],i);
        }
        return buildTreeNow(preorder,0,preorder.length-1,inorder,0,inorder.length-1,inMap);

        
    }
}

[106. Construct Binary Tree from Inorder and Postorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-inorder-and-postorder-traversal/)
Medium
Companies:
 Shopee ✯  
Given two integer arrays inorder and postorder where inorder is the inorder traversal of a binary tree and postorder is the postorder traversal of the same tree, construct and return the binary tree.

 

Example 1:


Input: inorder = [9,3,15,20,7], postorder = [9,15,7,20,3]
Output: [3,9,20,null,null,15,7]
Example 2:

Input: inorder = [-1], postorder = [-1]
Output: [-1]
 

Constraints:

1 <= inorder.length <= 3000
postorder.length == inorder.length
-3000 <= inorder[i], postorder[i] <= 3000
inorder and postorder consist of unique values.
Each value of postorder also appears in inorder.
inorder is guaranteed to be the inorder traversal of the tree.
postorder is guaranteed to be the postorder traversal of the tree.

Solution:
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public TreeNode buildTreeNow(int[] inOrder,int is,int ie,int[] postOrder,int ps,int pe,     HashMap<Integer,Integer> mp){

        if(is > ie || ps > pe)
            return null;
        int inRoot = mp.get(postOrder[pe]);
        int numsLeft = inRoot - is;
        TreeNode node = new TreeNode(postOrder[pe]);

        node.left = buildTreeNow(inOrder,is,inRoot-1,postOrder,ps,ps+numsLeft-1,mp);

        node.right = buildTreeNow(inOrder,inRoot+1,ie,postOrder,ps+numsLeft,pe-1,mp);

        return node;



    }
    public TreeNode buildTree(int[] inorder, int[] postorder) {
        if(inorder == null || postorder == null || inorder.length != postorder.length)
            return null;
        HashMap<Integer,Integer> mp = new HashMap<>();
        for(int i = 0;i<inorder.length;i++){
            mp.put(inorder[i],i);
        } 

        return buildTreeNow(inorder,0,inorder.length-1,postorder,0,postorder.length-1,mp);

    }
}

[297. Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/)
Hard
Companies:
 Amazon ✯   Microsoft ✯   LinkedIn ✯   DoorDash ✯   Uber ✯   Nvidia   tiktok   Google   Oracle  

Serialization is the process of converting a data structure or object into a sequence of bits so that it can be stored in a file or memory buffer, or transmitted across a network connection link to be reconstructed later in the same or another computer environment.

Design an algorithm to serialize and deserialize a binary tree. There is no restriction on how your serialization/deserialization algorithm should work. You just need to ensure that a binary tree can be serialized to a string and this string can be deserialized to the original tree structure.

Clarification: The input/output format is the same as [how LeetCode serializes a binary tree](https://support.leetcode.com/hc/en-us/articles/32442719377939-How-to-create-test-cases-on-LeetCode#h_01J5EGREAW3NAEJ14XC07GRW1A). You do not necessarily need to follow this format, so please be creative and come up with different approaches yourself.

 

Example 1:


Input: root = [1,2,3,null,null,4,5]
Output: [1,2,3,null,null,4,5]
Example 2:

Input: root = []
Output: []
 

Constraints:

The number of nodes in the tree is in the range [0, 104].
-1000 <= Node.val <= 1000
Solution:
















[144. Binary Tree Preorder Traversal](https://leetcode.com/problems/binary-tree-preorder-traversal/)

Companies:
 TCS ✯   Adobe ✯   Google ✯  
Given the root of a binary tree, return the preorder traversal of its nodes' values.

 

Example 1:

Input: root = [1,null,2,3]

Output: [1,2,3]

Explanation:



Example 2:

Input: root = [1,2,3,4,5,null,8,null,null,6,7,9]

Output: [1,2,4,5,6,7,3,8,9]

Explanation:



Example 3:

Input: root = []

Output: []

Example 4:

Input: root = [1]

Output: [1]

 

Constraints:

The number of nodes in the tree is in the range [0, 100].
-100 <= Node.val <= 100
 

Follow up: Recursive solution is trivial, could you do it iteratively?
Solution:
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 * int val;
 * TreeNode left;
 * TreeNode right;
 * TreeNode() {}
 * TreeNode(int val) { this.val = val; }
 * TreeNode(int val, TreeNode left, TreeNode right) {
 * this.val = val;
 * this.left = left;
 * this.right = right;
 * }
 * }
 */
class Solution {
   public List<Integer> preorderTraversal(TreeNode root) {

        List<Integer> res = new ArrayList<>();
        
        TreeNode curr = root;
        while(curr != null){
            if(curr.left == null){
                res.add(curr.val);
                curr = curr.right;
            }
            else{
                TreeNode prec = curr.left;
                while(prec.right != null && prec.right != curr){
                    prec = prec.right;
                }
                if(prec.right == null){
                    res.add(curr.val);
                    prec.right = curr;
                    curr = curr.left;
                }
                else{
                    prec.right = null;
                    curr = curr.right;
                }

            }
        }
        return res;
    }
}

[114. Flatten Binary Tree to Linked List](https://leetcode.com/problems/flatten-binary-tree-to-linked-list/)

Medium

Companies:
 Facebook ✯   Amazon ✯   Microsoft ✯   Salesforce ✯  
Hint
Given the root of a binary tree, flatten the tree into a "linked list":

The "linked list" should use the same TreeNode class where the right child pointer points to the next node in the list and the left child pointer is always null.
The "linked list" should be in the same order as a [pre-order traversal](https://en.wikipedia.org/wiki/Tree_traversal#Pre-order,_NLR) of the binary tree.
 

Example 1:


Input: root = [1,2,5,3,4,null,6]
Output: [1,null,2,null,3,null,4,null,5,null,6]
Example 2:

Input: root = []
Output: []
Example 3:

Input: root = [0]
Output: [0]
 

Constraints:

The number of nodes in the tree is in the range [0, 2000].
-100 <= Node.val <= 100
 

Follow up: Can you flatten the tree in-place (with O(1) extra space)?

Solution:
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public void flatten(TreeNode root) {
        if(root == null)
            return;
        Stack<TreeNode> st = new Stack<>();
        st.push(root);
        while(!st.isEmpty()){
            TreeNode node = st.pop();
            if(node.right != null){
                st.push(node.right);
            }
            if(node.left != null){
                st.push(node.left);
            }

            if(!st.isEmpty())
                node.right = st.peek();
            node.left = null;
        }
    }
}


Morris Travesal algorithm for pre order traversal (very hard not easy to understand)
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 * int val;
 * TreeNode left;
 * TreeNode right;
 * TreeNode() {}
 * TreeNode(int val) { this.val = val; }
 * TreeNode(int val, TreeNode left, TreeNode right) {
 * this.val = val;
 * this.left = left;
 * this.right = right;
 * }
 * }
 */
class Solution {
   public List<Integer> preorderTraversal(TreeNode root) {

        List<Integer> res = new ArrayList<>();
        
        TreeNode curr = root;
        while(curr != null){
            if(curr.left == null){
                res.add(curr.val);
                curr = curr.right;
            }
            else{
                TreeNode prec = curr.left;
                while(prec.right != null && prec.right != curr){
                    prec = prec.right;
                }
                if(prec.right == null){
                    res.add(curr.val);
                    prec.right = curr;
                    curr = curr.left;
                }
                else{
                    prec.right = null;
                    curr = curr.right;
                }
            }
        }
        return res;
        
    }
}

                                                           ## Binary search 

[700. Search in a Binary Search Tree](https://leetcode.com/problems/search-in-a-binary-search-tree/)
Solved

Companies:
 Amazon ✯  
You are given the root of a binary search tree (BST) and an integer val.

Find the node in the BST that the node's value equals val and return the subtree rooted with that node. If such a node does not exist, return null.

Example 1:


Input: root = [4,2,7,1,3], val = 2
Output: [2,1,3]
Example 2:


Input: root = [4,2,7,1,3], val = 5
Output: []
 

Constraints:

The number of nodes in the tree is in the range [1, 5000].
1 <= Node.val <= 107
root is a binary search tree.
1 <= val <= 107

Solution:
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public TreeNode searchBST(TreeNode root, int val) {

        if(root == null)
            return null;
        if(root.val == val)
            return root;
        else if(val < root.val)
            return searchBST(root.left,val);
        else
            return searchBST(root.right,val);
        
    }
}

[701. Insert into a Binary Search Tree](https://leetcode.com/problems/insert-into-a-binary-search-tree/)
Solved
Medium

Companies:
 LinkedIn ✯   Amazon ✯   Goldman Sachs ✯  
You are given the root node of a binary search tree (BST) and a value to insert into the tree. Return the root node of the BST after the insertion. It is guaranteed that the new value does not exist in the original BST.

Notice that there may exist multiple valid ways for the insertion, as long as the tree remains a BST after insertion. You can return any of them.

 

Example 1:


Input: root = [4,2,7,1,3], val = 5
Output: [4,2,7,1,3,5]
Explanation: Another accepted tree is:

Example 2:

Input: root = [40,20,60,10,30,50,70], val = 25
Output: [40,20,60,10,30,50,70,null,null,25]
Example 3:

Input: root = [4,2,7,1,3,null,null,null,null,null,null], val = 5
Output: [4,2,7,1,3,5]

Solution:
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public TreeNode insertIntoBST(TreeNode root, int val) {
        TreeNode curr = root;
        if(root == null)
            return new TreeNode(val);
        while(true){
            if(val < root.val){
                if(root.left == null){
                    root.left = new TreeNode(val);
                    break;
                }
                root = root.left;
            }
            else{

                if(root.right == null){
                    root.right = new TreeNode(val);
                    break;
                }
                root = root.right;
            }
        }
        return curr;
    }
}

[450. Delete Node in a BST](https://leetcode.com/problems/delete-node-in-a-bst/)
Solved
Medium

Companies:
 Amazon ✯   Microsoft ✯   Oracle ✯   Google ✯   LinkedIn ✯  

Given a root node reference of a BST and a key, delete the node with the given key in the BST. Return the root node reference (possibly updated) of the BST.

Basically, the deletion can be divided into two stages:

Search for a node to remove.
If the node is found, delete the node.
 

Example 1:


Input: root = [5,3,6,2,4,null,7], key = 3
Output: [5,4,6,2,null,null,7]
Explanation: Given key to delete is 3. So we find the node with value 3 and delete it.
One valid answer is [5,4,6,2,null,null,7], shown in the above BST.
Please notice that another valid answer is [5,2,6,null,4,null,7] and it's also accepted.

Example 2:

Input: root = [5,3,6,2,4,null,7], key = 0
Output: [5,3,6,2,4,null,7]
Explanation: The tree does not contain a node with value = 0.
Example 3:

Input: root = [], key = 0
Output: []
 

Constraints:

The number of nodes in the tree is in the range [0, 104].
-105 <= Node.val <= 105
Each node has a unique value.
root is a valid binary search tree.
-105 <= key <= 105

Solution:
class Solution {
    public TreeNode deleteNode(TreeNode root, int key) {

        if(root == null)
            return null;
        TreeNode node =  root;
    
        if(root.val == key)
            return getRightTree(root);

        while(root != null){
            if(key < root.val){
                if(root.left != null && root.left.val == key){
                    root.left = getRightTree(root.left);
                    break;
                }
                else{
                    root = root.left;
                }
            }
            else{
                if(root.right != null && root.right.val == key){
                    root.right = getRightTree(root.right);
                    break;
                }
                else
                    root = root.right;
            }
        }
        return node;
    }

    public TreeNode getRightTree(TreeNode node){
            if(node.left == null)
                return node.right;
            else if(node.right == null)
                return node.left;
            
            else{
                TreeNode rightTree =  node.right;
                TreeNode rightLast =  findRightPtr(node.left);
                rightLast.right = rightTree;
            }
            return node.left;

        }

         public TreeNode findRightPtr(TreeNode node){
            if(node.right == null)
                return node;
            return findRightPtr(node.right);
        }
}

[230. Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/)
Solved
Medium

Companies:
 Uber ✯   Amazon ✯   Facebook ✯   Microsoft ✯   LinkedIn ✯  

Hint
Given the root of a binary search tree, and an integer k, return the kth smallest value (1-indexed) of all the values of the nodes in the tree.

Example 1:

Input: root = [3,1,4,null,2], k = 1
Output: 1
Example 2:


Input: root = [5,3,6,2,4,null,null,1], k = 3
Output: 3
 

Constraints:

The number of nodes in the tree is n.
1 <= k <= n <= 104
0 <= Node.val <= 104
 

Follow up: If the BST is modified often (i.e., we can do insert and delete operations) and you need to find the kth smallest frequently, how would you optimize?

Solution:
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    int result;
    int count;
    public int kthSmallest(TreeNode root, int k) {
        findElement(root,k);

        return result;
    }

    public void findElement(TreeNode node,int k){
        if(node == null)
            return;
        findElement(node.left,k);
        count++;
        if(count == k)
            result = node.val;
        findElement(node.right,k);
    }
}

[98. Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/)
Solved
Medium

Companies:
 Amazon ✯   Bloomberg ✯   Facebook ✯   Microsoft ✯   Adobe ✯   Qualtrics   VMware   Oracle   tiktok  

Given the root of a binary tree, determine if it is a valid binary search tree (BST).

A valid BST is defined as follows:

The left subtree of a node contains only nodes with keys less than the node's key.
The right subtree of a node contains only nodes with keys greater than the node's key.
Both the left and right subtrees must also be binary search trees.
 

Example 1:


Input: root = [2,1,3]
Output: true
Example 2:


Input: root = [5,1,4,null,null,3,6]
Output: false
Explanation: The root node's value is 5 but its right child's value is 4.
 

Constraints:

The number of nodes in the tree is in the range [1, 104].
-231 <= Node.val <= 231 - 1

Solution:
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public boolean isValid(TreeNode root,long min,long max){
        if(root == null)
            return true;
        if(root.val <= min || root.val >= max) return false;
        return isValid(root.left,min,root.val) && isValid(root.right,root.val,max);
        
    }
    public boolean isValidBST(TreeNode root) {

        return isValid(root,Long.MIN_VALUE,Long.MAX_VALUE);
        
    }
}

[235. Lowest Common Ancestor of a Binary Search Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/)
Solved
Medium
Companies:
 LinkedIn ✯   Facebook ✯   Amazon ✯   Apple ✯   Google ✯   Microsoft  
Given a binary search tree (BST), find the lowest common ancestor (LCA) node of two given nodes in the BST.

According to the [definition of LCA on Wikipedia](https://en.wikipedia.org/wiki/Lowest_common_ancestor): “The lowest common ancestor is defined between two nodes p and q as the lowest node in T that has both p and q as descendants (where we allow a node to be a descendant of itself).”

 

Example 1:


Input: root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 8
Output: 6
Explanation: The LCA of nodes 2 and 8 is 6.
Example 2:


Input: root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 4
Output: 2
Explanation: The LCA of nodes 2 and 4 is 2, since a node can be a descendant of itself according to the LCA definition.
Example 3:

Input: root = [2,1], p = 2, q = 1
Output: 2
 

Constraints:

The number of nodes in the tree is in the range [2, 105].
-109 <= Node.val <= 109
All Node.val are unique.
p != q
p and q will exist in the BST.

Solution:
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode(int x) { val = x; }
 * }
 */

class Solution {
    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {

        if(root == null)
            return null;
        int curr = root.val;
        if(curr < p.val && curr < q.val)
            return lowestCommonAncestor(root.right,p,q);
        if(curr > p.val && curr > q.val)
            return  lowestCommonAncestor(root.left,p,q);
        return root;
        
    }
}
[27. Remove Element](https://leetcode.com/problems/remove-element/)
Solved


Companies:
 Amazon ✯   Apple ✯   Adobe ✯   Google ✯   Microsoft ✯  
Hint
Given an integer array nums and an integer val, remove all occurrences of val in nums [in-place](https://en.wikipedia.org/wiki/In-place_algorithm). The order of the elements may be changed. Then return the number of elements in nums which are not equal to val.

Consider the number of elements in nums which are not equal to val be k, to get accepted, you need to do the following things:

Change the array nums such that the first k elements of nums contain the elements which are not equal to val. The remaining elements of nums are not important as well as the size of nums.
Return k.
Custom Judge:

The judge will test your solution with the following code:

int[] nums = [...]; // Input array
int val = ...; // Value to remove
int[] expectedNums = [...]; // The expected answer with correct length.
                            // It is sorted with no values equaling val.

int k = removeElement(nums, val); // Calls your implementation

assert k == expectedNums.length;
sort(nums, 0, k); // Sort the first k elements of nums
for (int i = 0; i < actualLength; i++) {
    assert nums[i] == expectedNums[i];
}
If all assertions pass, then your solution will be accepted.

 

Example 1:

Input: nums = [3,2,2,3], val = 3
Output: 2, nums = [2,2,_,_]
Explanation: Your function should return k = 2, with the first two elements of nums being 2.
It does not matter what you leave beyond the returned k (hence they are underscores).
Example 2:

Input: nums = [0,1,2,2,3,0,4,2], val = 2
Output: 5, nums = [0,1,4,0,3,_,_,_]
Explanation: Your function should return k = 5, with the first five elements of nums containing 0, 0, 1, 3, and 4.
Note that the five elements can be returned in any order.
It does not matter what you leave beyond the returned k (hence they are underscores).
 

Constraints:

0 <= nums.length <= 100
0 <= nums[i] <= 50
0 <= val <= 100

Solution:
class Solution {
    public int removeElement(int[] nums, int val) {
        int j = 0;
        for(int i = 0;i<nums.length;i++){
            if(nums[i] != val){
                nums[j] = nums[i];
                j++;
            }
        }
        return j;
    }
}


[80. Remove Duplicates from Sorted Array II](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/)
Solved
Medium

Companies:
 Adobe ✯  
Given an integer array nums sorted in non-decreasing order, remove some duplicates [in-place](https://en.wikipedia.org/wiki/In-place_algorithm) such that each unique element appears at most twice. The relative order of the elements should be kept the same.

Since it is impossible to change the length of the array in some languages, you must instead have the result be placed in the first part of the array nums. More formally, if there are k elements after removing the duplicates, then the first k elements of nums should hold the final result. It does not matter what you leave beyond the first k elements.

Return k after placing the final result in the first k slots of nums.

Do not allocate extra space for another array. You must do this by modifying the input array [in-place](https://en.wikipedia.org/wiki/In-place_algorithm) with O(1) extra memory.

Custom Judge:

The judge will test your solution with the following code:

int[] nums = [...]; // Input array
int[] expectedNums = [...]; // The expected answer with correct length

int k = removeDuplicates(nums); // Calls your implementation

assert k == expectedNums.length;
for (int i = 0; i < k; i++) {
    assert nums[i] == expectedNums[i];
}
If all assertions pass, then your solution will be accepted.

 

Example 1:

Input: nums = [1,1,1,2,2,3]
Output: 5, nums = [1,1,2,2,3,_]
Explanation: Your function should return k = 5, with the first five elements of nums being 1, 1, 2, 2 and 3 respectively.
It does not matter what you leave beyond the returned k (hence they are underscores).
Example 2:

Input: nums = [0,0,1,1,1,1,2,3,3]
Output: 7, nums = [0,0,1,1,2,3,3,_,_]
Explanation: Your function should return k = 7, with the first seven elements of nums being 0, 0, 1, 1, 2, 3 and 3 respectively.
It does not matter what you leave beyond the returned k (hence they are underscores).
 

Constraints:

1 <= nums.length <= 3 * 104
-104 <= nums[i] <= 104
nums is sorted in non-decreasing order.

Solution:
class Solution {
    public int removeDuplicates(int[] nums) {
        int j = 1;
        for(int i = 2;i<nums.length;i++){
            if(nums[i] != nums[j-1]){
                j++;
                nums[j] = nums[i];
            }
        }
        return j+1;
    }
}

[189. Rotate Array](https://leetcode.com/problems/rotate-array/)

Medium

Companies:
 Amazon ✯   Microsoft ✯   Google ✯   Facebook ✯   Yahoo ✯   tcs   Salesforce  

Hint
Given an integer array nums, rotate the array to the right by k steps, where k is non-negative.

 

Example 1:

Input: nums = [1,2,3,4,5,6,7], k = 3
Output: [5,6,7,1,2,3,4]
Explanation:
rotate 1 steps to the right: [7,1,2,3,4,5,6]
rotate 2 steps to the right: [6,7,1,2,3,4,5]
rotate 3 steps to the right: [5,6,7,1,2,3,4]
Example 2:

Input: nums = [-1,-100,3,99], k = 2
Output: [3,99,-1,-100]
Explanation: 
rotate 1 steps to the right: [99,-1,-100,3]
rotate 2 steps to the right: [3,99,-1,-100]
 

Constraints:

1 <= nums.length <= 105
-231 <= nums[i] <= 231 - 1
0 <= k <= 105

Solution:
class Solution {
    public void rotate(int[] nums, int k) {
        int len = nums.length;
        k = k % len;

        reverse(nums,0,len-1);
        reverse(nums,0,k-1);
        reverse(nums,k,len-1);
        
    }
    public void reverse(int[] arr,int start,int end){
        while(start < end){
            int endVal = arr[end];
            arr[end] = arr[start];
            arr[start] = endVal;
            start++;
            end--;
        }

    }
}

[1008. Construct Binary Search Tree from Preorder Traversal](https://leetcode.com/problems/construct-binary-search-tree-from-preorder-traversal/)
Solved
Medium

Companies:
 Amazon ✯   Microsoft ✯   Facebook ✯   Bloomberg ✯  
Given an array of integers preorder, which represents the preorder traversal of a BST (i.e., binary search tree), construct the tree and return its root.

It is guaranteed that there is always possible to find a binary search tree with the given requirements for the given test cases.

A binary search tree is a binary tree where for every node, any descendant of Node.left has a value strictly less than Node.val, and any descendant of Node.right has a value strictly greater than Node.val.

A preorder traversal of a binary tree displays the value of the node first, then traverses Node.left, then traverses Node.right.

 

Example 1:


Input: preorder = [8,5,1,7,10,12]
Output: [8,5,10,1,7,null,12]
Example 2:

Input: preorder = [1,3]
Output: [1,null,3]
 

Constraints:

1 <= preorder.length <= 100
1 <= preorder[i] <= 1000
All the values of preorder are unique.

Solution:
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public TreeNode bstFromPreorder(int[] preorder) {
        return constructBst(preorder,Integer.MAX_VALUE,Integer.MIN_VALUE,new int[]{0});
    }

    public TreeNode constructBst(int[] preOrder,int max,int min, int[] ind){
        
        if(ind[0] >= preOrder.length)
            return null;
        int val = preOrder[ind[0]];
        
        if(val < min || val > max)
            return null;
            
        TreeNode node = new TreeNode(preOrder[ind[0]]);
        ind[0]++;
        node.left = constructBst(preOrder,val,min,ind);
        node.right = constructBst(preOrder,max,val,ind);


        return node;
    }
}

[173. Binary Search Tree Iterator](https://leetcode.com/problems/binary-search-tree-iterator/)

Medium
Companies:
 Facebook ✯   Microsoft ✯   Amazon ✯   Bloomberg ✯   Salesforce ✯   Google  
Implement the BSTIterator class that represents an iterator over the [in-order traversal](https://en.wikipedia.org/wiki/Tree_traversal#In-order_(LNR)) of a binary search tree (BST):

BSTIterator(TreeNode root) Initializes an object of the BSTIterator class. The root of the BST is given as part of the constructor. The pointer should be initialized to a non-existent number smaller than any element in the BST.
boolean hasNext() Returns true if there exists a number in the traversal to the right of the pointer, otherwise returns false.
int next() Moves the pointer to the right, then returns the number at the pointer.
Notice that by initializing the pointer to a non-existent smallest number, the first call to next() will return the smallest element in the BST.

You may assume that next() calls will always be valid. That is, there will be at least a next number in the in-order traversal when next() is called.

 

Example 1:


Input
["BSTIterator", "next", "next", "hasNext", "next", "hasNext", "next", "hasNext", "next", "hasNext"]
[[[7, 3, 15, null, null, 9, 20]], [], [], [], [], [], [], [], [], []]
Output
[null, 3, 7, true, 9, true, 15, true, 20, false]

Explanation
BSTIterator bSTIterator = new BSTIterator([7, 3, 15, null, null, 9, 20]);
bSTIterator.next();    // return 3
bSTIterator.next();    // return 7
bSTIterator.hasNext(); // return True
bSTIterator.next();    // return 9
bSTIterator.hasNext(); // return True
bSTIterator.next();    // return 15
bSTIterator.hasNext(); // return True
bSTIterator.next();    // return 20
bSTIterator.hasNext(); // return False
 

Constraints:

The number of nodes in the tree is in the range [1, 105].
0 <= Node.val <= 106
At most 105 calls will be made to hasNext, and next.
 

Follow up:

Could you implement next() and hasNext() to run in average O(1) time and use O(h) memory, where h is the height of the tree?

Solution:
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class BSTIterator {

    Stack<TreeNode> st;

    public BSTIterator(TreeNode root) {
        st = new Stack<>();
        pushLeft(root);
    }

    public void pushLeft(TreeNode node){
        while(node != null){
            st.push(node);
            node = node.left;
        }
    }
    
    public int next() {
       TreeNode node = st.pop();
       if(node.right != null)
            pushLeft(node.right);
        return node.val;
    }
    
    public boolean hasNext() {
        return !st.isEmpty();
    }
}

/**
 * Your BSTIterator object will be instantiated and called as such:
 * BSTIterator obj = new BSTIterator(root);
 * int param_1 = obj.next();
 * boolean param_2 = obj.hasNext();
 */

[653. Two Sum IV - Input is a BST](https://leetcode.com/problems/two-sum-iv-input-is-a-bst/)
Solved

Companies:
 Amazon ✯   Uber ✯  

Given the root of a binary search tree and an integer k, return true if there exist two elements in the BST such that their sum is equal to k, or false otherwise.


Example 1:


Input: root = [5,3,6,2,4,null,7], k = 9
Output: true
Example 2:


Input: root = [5,3,6,2,4,null,7], k = 28
Output: false
 

Constraints:

The number of nodes in the tree is in the range [1, 104].
-104 <= Node.val <= 104
root is guaranteed to be a valid binary search tree.
-105 <= k <= 105

Solution:
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
 class BSTInit{
    Stack<TreeNode> st = new Stack<>();
    boolean reverse = true;

    public BSTInit(TreeNode node,boolean reverse){
        this.reverse = reverse;
        pushAll(node);
    }

    public boolean hasNext(){
        return !st.isEmpty();
    }
    
    public int next(){
        TreeNode node = st.pop();
        if(reverse == false){
            pushAll(node.right);
        }
        else{
            pushAll(node.left);
        }
        return node.val;
    }

    public void pushAll(TreeNode node){
        while(node != null){
            st.push(node);
            if(reverse == false){
                node = node.left;
            }
            else{
                node = node.right;
            }
        }
    }

 }
class Solution {
    public boolean findTarget(TreeNode root, int k) {

        if(root == null)
            return false;
        BSTInit left = new BSTInit(root,false);
        BSTInit right = new BSTInit(root,true);
        
        int i = left.next();
        int j = right.next();

        while(i < j){
            if(i + j == k)
                return true;
            else if(i + j < k)
                i = left.next();
            else
                j = right.next();
        }

        return false;
        
    }
}


[99. Recover Binary Search Tree](https://leetcode.com/problems/recover-binary-search-tree/)
Solved
Medium

Companies:
 Amazon ✯   Microsoft ✯   Apple ✯   Google ✯   Adobe ✯   Bloomberg  
You are given the root of a binary search tree (BST), where the values of exactly two nodes of the tree were swapped by mistake. Recover the tree without changing its structure.

Example 1:


Input: root = [1,3,null,null,2]
Output: [3,1,null,null,2]
Explanation: 3 cannot be a left child of 1 because 3 > 1. Swapping 1 and 3 makes the BST valid.
Example 2:


Input: root = [3,1,4,null,null,2]
Output: [2,1,4,null,null,3]
Explanation: 2 cannot be in the right subtree of 3 because 2 < 3. Swapping 2 and 3 makes the BST valid.
 

Constraints:

The number of nodes in the tree is in the range [2, 1000].
-231 <= Node.val <= 231 - 1
 

Follow up: A solution using O(n) space is pretty straight-forward. Could you devise a constant O(1) space solution?

Solution:
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    private TreeNode first,middle,prev,last;
    public void recoverTree(TreeNode root) {
        // this problem is solved using the inorder traversal
        //inorder    left.     root.    right.  
        //which is a sorted traversal
        first = middle = last = null;
        prev = new TreeNode(Integer.MIN_VALUE);
        inOrder(root);

        if(first != null && last != null){
            int temp = first.val;
            first.val = last.val;
            last.val = temp;
        }
        else{
            int temp = first.val;
            first.val = middle.val;
            middle.val = temp;
        }
    }

    public void inOrder(TreeNode root){
        if(root == null)
            return;
        inOrder(root.left);
        if(prev != null && root.val < prev.val){
            if(first == null){
                first = prev;
                middle = root;
            }
            else{
                last = root;
            }
        }
        prev = root;
        inOrder(root.right);

    }
}

Given a BST and a number X, find Ceil of X.
Note: Ceil(X) is a number that is either equal to X or is immediately greater than X.

If Ceil could not be found, return -1.

Example 1:

Input: root = [5, 1, 7, N, 2, N, N, N, 3], X = 3
      5
    /   \
   1     7
    \
     2 
      \
       3
Output: 3
Explanation: We find 3 in BST, so ceil of 3 is 3.
Example 2:

Input: root = [10, 5, 11, 4, 7, N, N, N, N, N, 8], X = 6
     10
    /  \
   5    11
  / \ 
 4   7
      \
       8
Output: 7
Explanation: We find 7 in BST, so ceil of 6 is 7.
Your task:
You don't need to read input or print anything. Just complete the function findCeil() to implement ceil in BST which returns the ceil of X in the given BST.

Constraints:
1 <= Number of nodes <= 105
1 <= Value of nodes<= 105

Company Tags
[Samsung]

Solution:
class Tree {
    // Function to return the ceil of given number in BST.
    int findCeil(Node root, int key) {
        int ceil = -1;
        if (root == null) return ceil;
        while(root != null){
            if(root.data == key)
            return ceil = root.data;
        if(key > root.data)
            root = root.right;
            
        else{
            ceil = root.data;
            root = root.left;
        }
        }
        
        return ceil;
            
    }
}



Floor in BST
Difficulty: Medium

You are given a BST(Binary Search Tree) with n number of nodes and value x. your task is to find the greatest value node of the BST which is smaller than or equal to x.
Note: when x is smaller than the smallest node of BST then returns -1.

Examples:

Input:
n = 7               2
                     \
                      81
                    /     \
                 42       87
                   \       \
                    66      90
                   /
                 45
x = 87
Output: 87
Explanation: 87 is present in tree so floor will be 87.
Input:
n = 4                     6
                           \
                            8
                          /   \
                        7       9
x = 11
Output: 9
Input:
n = 4                     6
                           \
                            8
                          /   \
                        7       9
x = 5
Output: -1
Constraint:
1 <= Noda data <= 109
1 <= n <= 105

Solution:
class Solution {
    public static int floor(Node root, int x) {
        int floor = -1;
        if(root == null)
            return floor;
        while(root != null){
            if(root.data == x)
            return floor = root.data;
        if(x > root.data){
            floor = root.data;
            root = root.right;
        }
        else
            root = root.left;
        }
        return floor;
    }
}


Inorder Successor in BST
Difficulty: Easy

Given a BST, and a reference to a Node k in the BST. Find the Inorder Successor of the given node in the BST. If there is no successor, return -1. 

Examples :

Input: root = [2, 1, 3], k = 2
      2
    /   \
   1     3
Output: 3 
Explanation: Inorder traversal : 1 2 3 Hence, inorder successor of 2 is 3.
Input: root = [20, 8, 22, 4, 12, N, N, N, N, 10, 14], k = 8
             20
            /   \
           8     22
          / \
         4   12
            /  \
           10   14
Output: 10
Explanation: Inorder traversal: 4 8 10 12 14 20 22. Hence, successor of 8 is 10.
Input: root = [2, 1, 3], k = 3
      2
    /   \
   1     3
Output: -1 
Explanation: Inorder traversal : 1 2 3 Hence, inorder successor of 3 is null.
Constraints:
1 <= n <= 105, where n is the number of nodes

Company Tags
[Morgan Stanley][Amazon][Microsoft]

Solution:
class Solution {
    // returns the inorder successor of the Node x in BST (rooted at 'root')
    public int inorderSuccessor(Node root, Node x) {
        int res = -1;
        while(root != null){
            if(root.data <= x.data){
                root = root.right;
            }
            else{
                res = root.data;
                root = root.left;
            }
        }
        return res;
    }
}


//{ Driver Code Starts
//Initial Template for Java

/*package whatever //do not write package name here */

import java.io.*;
import java.util.*;
import java.math.*;

class Node  
{ 
    int data; 
    Node left, right; 
   
    public Node(int d)  
    { 
        data = d; 
        left = right = null; 
    } 
}

class GFG
{
    static Node buildTree(String str)
    {
        // Corner Case
        if(str.length() == 0 || str.equals('N'))
            return null;
        String[] s = str.split(" ");
        
        Node root = new Node(Integer.parseInt(s[0]));
        Queue <Node> q = new LinkedList<Node>();
        q.add(root);
        
        // Starting from the second element
        int i = 1;
        while(!q.isEmpty() && i < s.length)
        {
              // Get and remove the front of the queue
              Node currNode = q.remove();
        
              // Get the curr node's value from the string
              String currVal = s[i];
        
              // If the left child is not null
              if(!currVal.equals("N")) 
              {
        
                  // Create the left child for the curr node
                  currNode.left = new Node(Integer.parseInt(currVal));
        
                  // Push it to the queue
                  q.add(currNode.left);
              }
        
              // For the right child
              i++;
              if(i >= s.length)
                  break;
              currVal = s[i];
        
              // If the right child is not null
              if(!currVal.equals("N")) 
              {
        
                  // Create the right child for the curr node
                  currNode.right = new Node(Integer.parseInt(currVal));
        
                  // Push it to the queue
                  q.add(currNode.right);
              }
              
              i++;
        }
    
        return root;
    }
    
    public static void main(String args[]) throws IOException {
    
       BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        int t = Integer.parseInt(br.readLine().trim());
        while(t>0)
        {
            String s = br.readLine();
            Node root = buildTree(s);
            
            Solution T = new Solution();
            System.out.println(T.largestBst(root));
            
            t--;
        }
    }
}


// } Driver Code Ends


//User function Template for Java

// class Node  
// { 
//     int data; 
//     Node left, right; 
   
//     public Node(int d)  
//     { 
//         data = d; 
//         left = right = null; 
//     } 
// }

class TreeNode {
    int max,min,size;
    public TreeNode(int max,int min,int size){
        this.max = max;
        this.min = min;
        this.size = size;
    }
}



Largest BST
Difficulty: Medium

You're given a binary tree. Your task is to find the size of the largest subtree within this binary tree that also satisfies the properties of a Binary Search Tree (BST). The size of a subtree is defined as the number of nodes it contains.

Note: A subtree of the binary tree is considered a BST if for every node in that subtree, the left child is less than the node, and the right child is greater than the node, without any duplicate values in the subtree.

Examples :

Input: root = [5, 2, 4, 1, 3]
Root-to-leaf-path-sum-equal-to-a-given-number-copy
Output: 3
Explanation:The following sub-tree is a BST of size 3
Balance-a-Binary-Search-Tree-3-copy
Input: root = [6, 7, 3, N, 2, 2, 4]

Output: 3
Explanation: The following sub-tree is a BST of size 3:

Constraints:
1 ≤ number of nodes ≤ 105
1 ≤ node->data ≤ 105

Company Tags
[Flipkart][Amazon][Microsoft][Samsung][D-E-Shaw](https://www.geeksforgeeks.org/explore?company[]=D-E-Shaw)

Solution:
class Solution{
    
    public static TreeNode largestBSTSubTree(Node root){
        if(root == null)
            return new TreeNode(Integer.MIN_VALUE,Integer.MAX_VALUE,0);
            
        TreeNode left = largestBSTSubTree(root.left);
        TreeNode right = largestBSTSubTree(root.right);
        
        if(left.max < root.data && root.data < right.min){
            return new TreeNode(Math.max(root.data,right.max),
                            Math.min(root.data,left.min),left.size + right.size +1);
        }
        return new TreeNode(Integer.MAX_VALUE,
                            Integer.MIN_VALUE,
                            Math.max(left.size,right.size));
    }
    
    // Return the size of the largest sub-tree which is also a BST
    static int largestBst(Node root)
    {
        return largestBSTSubTree(root).size;
    }  
}











                                                ## Bit manipulation
[2220. Minimum Bit Flips to Convert Number](https://leetcode.com/problems/minimum-bit-flips-to-convert-number/)
Solved


Companies:
 persistent systems ✯  

Hint
A bit flip of a number x is choosing a bit in the binary representation of x and flipping it from either 0 to 1 or 1 to 0.

For example, for x = 7, the binary representation is 111 and we may choose any bit (including any leading zeros not shown) and flip it. We can flip the first bit from the right to get 110, flip the second bit from the right to get 101, flip the fifth bit from the right (a leading zero) to get 10111, etc.
Given two integers start and goal, return the minimum number of bit flips to convert start to goal.

 

Example 1:

Input: start = 10, goal = 7
Output: 3
Explanation: The binary representation of 10 and 7 are 1010 and 0111 respectively. We can convert 10 to 7 in 3 steps:
- Flip the first bit from the right: 1010 -> 1011.
- Flip the third bit from the right: 1011 -> 1111.
- Flip the fourth bit from the right: 1111 -> 0111.
It can be shown we cannot convert 10 to 7 in less than 3 steps. Hence, we return 3.
Example 2:

Input: start = 3, goal = 4
Output: 3
Explanation: The binary representation of 3 and 4 are 011 and 100 respectively. We can convert 3 to 4 in 3 steps:
- Flip the first bit from the right: 011 -> 010.
- Flip the second bit from the right: 010 -> 000.
- Flip the third bit from the right: 000 -> 100.
It can be shown we cannot convert 3 to 4 in less than 3 steps. Hence, we return 3.
 

Constraints:

0 <= start, goal <= 109
 

Note: This question is the same as [461: Hamming Distance.](https://leetcode.com/problems/hamming-distance/description/)

Solution:
class Solution {
    public int minBitFlips(int start, int goal) {
        int bits = start ^ goal;
        return Integer.bitCount(bits);
    }
}



[202. Happy Number](https://leetcode.com/problems/happy-number/)
Solved

Companies:
 Google ✯   Apple ✯   Amazon ✯   Adobe ✯   Paypal ✯   Uber  
Write an algorithm to determine if a number n is happy.

A happy number is a number defined by the following process:

Starting with any positive integer, replace the number by the sum of the squares of its digits.
Repeat the process until the number equals 1 (where it will stay), or it loops endlessly in a cycle which does not include 1.
Those numbers for which this process ends in 1 are happy.
Return true if n is a happy number, and false if not.

 

Example 1:

Input: n = 19
Output: true
Explanation:
12 + 92 = 82
82 + 22 = 68
62 + 82 = 100
12 + 02 + 02 = 1
Example 2:

Input: n = 2
Output: false
 

Constraints:

1 <= n <= 231 - 1
Solution:
class Solution {
    public boolean isHappy(int n) {
        Set<Integer> set = new HashSet<>();
        while(n != 1 && !set.contains(n)){
            set.add(n);
            n = getNextNum(n);
        }
        return n==1;
    }

    public int getNextNum(int num){
        int sum = 0;
        while(num > 0){
            int dig = num%10;
            sum += dig * dig;
            num = num/10;
        }
        return sum;
    }
}

[78. Subsets](https://leetcode.com/problems/subsets/)
Solved
Medium

Companies:
 Facebook ✯   Amazon ✯   Google ✯   Bloomberg ✯   Microsoft ✯   Apple   Twitter   Reddit   Adobe   Uber  

Given an integer array nums of unique elements, return all possible subsets (the power set).

The solution set must not contain duplicate subsets. Return the solution in any order.


Example 1:

Input: nums = [1,2,3]
Output: [[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]]
Example 2:

Input: nums = [0]
Output: [[],[0]]
 

Constraints:

1 <= nums.length <= 10
-10 <= nums[i] <= 10
All the numbers of nums are unique.

Solution:
class Solution {
     //this is with bit manipulation very hard try with recursion
    public List<List<Integer>> subsets(int[] nums) {
        int len =  nums.length;

        List<List<Integer>> res = new ArrayList<>();

        int subSets = 1 << len;
        for(int i = 0;i<subSets;i++){
            List<Integer> lst = new ArrayList<>();
            for(int j = 0;j<len;j++){
                if((i & (1<<j)) != 0){
                    lst.add(nums[j]);
                }
            }
            res.add(lst);
        }
        return res;
    }
}

[347. Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)
Solved
Medium

Companies:
 Facebook ✯   Amazon ✯   Microsoft ✯   Google ✯   Oracle ✯   Uber   Apple   Bloomberg   Adobe   Cisco  

Given an integer array nums and an integer k, return the k most frequent elements. You may return the answer in any order.

 

Example 1:

Input: nums = [1,1,1,2,2,3], k = 2
Output: [1,2]
Example 2:

Input: nums = [1], k = 1
Output: [1]
 

Constraints:

1 <= nums.length <= 105
-104 <= nums[i] <= 104
k is in the range [1, the number of unique elements in the array].
It is guaranteed that the answer is unique.
 

Follow up: Your algorithm's time complexity must be better than O(n log n), where n is the array's size.

Solution:
class Solution {
    public int[] topKFrequent(int[] nums, int k) {


        Map<Integer,Integer> map = new HashMap<>();
        for(int num : nums){
            map.put(num,map.getOrDefault(num,0)+1);
        }
        PriorityQueue<Integer> que = new PriorityQueue<>(Comparator.comparingInt(map::get));
        for(int key : map.keySet()){
            que.add(key);
            if(que.size() > k)
                que.poll();
        }
        int[] res = new int[k];
        for(int i = 0;i<k;i++)
            res[i] = que.poll();

        return res;
    }
}


[137. Single Number II](https://leetcode.com/problems/single-number-ii/)
Solved
Medium

Companies:
 Amazon ✯   Google ✯   Apple ✯   Goldman Sachs ✯   ZS Associates ✯   Myntra   TCS   Tailnode   MAQ Software   ShareChat   Testbook.com  

Given an integer array nums where every element appears three times except for one, which appears exactly once. Find the single element and return it.

You must implement a solution with a linear runtime complexity and use only constant extra space.

 

Example 1:

Input: nums = [2,2,3,2]
Output: 3
Example 2:

Input: nums = [0,1,0,1,0,1,99]
Output: 99
 

Constraints:

1 <= nums.length <= 3 * 104
-231 <= nums[i] <= 231 - 1
Each element in nums appears exactly three times except for one element which appears once.

Solution:
class Solution {
    public int singleNumber(int[] nums) {
        int len = nums.length;
        Arrays.sort(nums);
        for(int i = 1;i<len;i += 3){
            if(nums[i-1] != nums[i]){
                return nums[i-1];
            }
        }
        return nums[len-1];
        
    }
}

[260. Single Number III](https://leetcode.com/problems/single-number-iii/)
Solved
Medium

Companies:
 Google ✯  

Given an integer array nums, in which exactly two elements appear only once and all the other elements appear exactly twice. Find the two elements that appear only once. You can return the answer in any order.

You must write an algorithm that runs in linear runtime complexity and uses only constant extra space.

 

Example 1:

Input: nums = [1,2,1,3,2,5]
Output: [3,5]
Explanation:  [5, 3] is also a valid answer.
Example 2:

Input: nums = [-1,0]
Output: [-1,0]
Example 3:

Input: nums = [0,1]
Output: [1,0]
 

Constraints:

2 <= nums.length <= 3 * 104
-231 <= nums[i] <= 231 - 1
Each integer in nums will appear twice, only two integers will appear once.

Solution:
class Solution {
    public int[] singleNumber(int[] nums) {
        int xor = 0;
        for(int num: nums)
            xor ^= num;

        int rightBit = xor & (-xor);
        int x = 0,y = 0;
        for(int num : nums){
            if((num & rightBit) == 0)
                x^= num;
            else
                y ^= num;
        }

        return new int[]{x,y};
        
    }
}

[29. Divide Two Integers](https://leetcode.com/problems/divide-two-integers/)
Solved
Medium

Companies:
 Facebook ✯   Amazon ✯   Google ✯   Microsoft ✯   Yahoo ✯   Bloomberg   Adobe  

Given two integers dividend and divisor, divide two integers without using multiplication, division, and mod operator.

The integer division should truncate toward zero, which means losing its fractional part. For example, 8.345 would be truncated to 8, and -2.7335 would be truncated to -2.

Return the quotient after dividing dividend by divisor.

Note: Assume we are dealing with an environment that could only store integers within the 32-bit signed integer range: [−231, 231 − 1]. For this problem, if the quotient is strictly greater than 231 - 1, then return 231 - 1, and if the quotient is strictly less than -231, then return -231.

 

Example 1:

Input: dividend = 10, divisor = 3
Output: 3
Explanation: 10/3 = 3.33333.. which is truncated to 3.
Example 2:

Input: dividend = 7, divisor = -3
Output: -2
Explanation: 7/-3 = -2.33333.. which is truncated to -2.
 

Constraints:

-231 <= dividend, divisor <= 231 - 1
divisor != 0


Solution:
class Solution {
    public int divide(int dividend, int divisor) {

        if (dividend == Integer.MIN_VALUE && divisor == -1) {
            return Integer.MAX_VALUE;
        }

        boolean sign = (dividend < 0) == (divisor < 0);

        long divd = Math.abs((long) dividend);
        long divs = Math.abs((long) divisor);
        int ans = 0;

        while (divd >= divs) {
            long temp = divs, multiple = 1;

            while (divd >= (temp << 1)) {
                temp <<= 1;
                multiple <<= 1;
            }

            ans += multiple;
            divd -= temp;
        }

        return sign ? ans : -ans;
    }
}
                                              ##Recursion & Backtracking

[78. Subsets](https://leetcode.com/problems/subsets/)
Solved
Medium

Companies:
 Facebook ✯   Amazon ✯   Google ✯   Bloomberg ✯   Microsoft ✯   Apple   Twitter   Reddit   Adobe   Uber 

Given an integer array nums of unique elements, return all possible subsets (the power set).

The solution set must not contain duplicate subsets. Return the solution in any order.

 

Example 1:

Input: nums = [1,2,3]
Output: [[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]]
Example 2:

Input: nums = [0]
Output: [[],[0]]
 

Constraints:

1 <= nums.length <= 10
-10 <= nums[i] <= 10
All the numbers of nums are unique.

Solution:
class Solution {
    public List<List<Integer>> possibleSubSeq(int pos, int[] nums, List<List<Integer>> lst, List<Integer> curr) {
        if (pos >= nums.length) {
            lst.add(new ArrayList<>(curr));
            return lst;
        }
        curr.add(nums[pos]);
        possibleSubSeq(pos + 1, nums, lst, curr);
        curr.remove(curr.size() - 1);
        possibleSubSeq(pos + 1, nums, lst, curr);
        return lst;
    }

    public List<List<Integer>> subsets(int[] nums) {
        List<List<Integer>> ret = new ArrayList<>();
        List<Integer> curr = new ArrayList<>();
        return possibleSubSeq(0, nums, ret, curr);
    }
}





[39. Combination Sum](https://leetcode.com/problems/combination-sum/)
Solved
Medium

Companies:
 Amazon ✯   Facebook ✯   Microsoft ✯   Airbnb ✯   Apple ✯   Adobe   Bloomberg   LinkedIn   ByteDance  

Given an array of distinct integers candidates and a target integer target, return a list of all unique combinations of candidates where the chosen numbers sum to target. You may return the combinations in any order.

The same number may be chosen from candidates an unlimited number of times. Two combinations are unique if the frequency of at least one of the chosen numbers is different.

The test cases are generated such that the number of unique combinations that sum up to target is less than 150 combinations for the given input.


Example 1:

Input: candidates = [2,3,6,7], target = 7
Output: [[2,2,3],[7]]
Explanation:
2 and 3 are candidates, and 2 + 2 + 3 = 7. Note that 2 can be used multiple times.
7 is a candidate, and 7 = 7.
These are the only two combinations.
Example 2:

Input: candidates = [2,3,5], target = 8
Output: [[2,2,2,2],[2,3,3],[3,5]]
Example 3:

Input: candidates = [2], target = 1
Output: []
 

Constraints:

1 <= candidates.length <= 30
2 <= candidates[i] <= 40
All elements of candidates are distinct.
1 <= target <= 40

Solution:
class Solution {
    public void countAll(int ind,int[] candidates,int target,int sum,List<List<Integer>> ret,List<Integer> curr){

        if(target == sum){
            ret.add(new ArrayList<>(curr));
            return;
        }

        if(ind == candidates.length || sum > target)
            return;

        curr.add(candidates[ind]);

        countAll(ind,candidates,target,sum+candidates[ind],ret,curr);
        curr.remove(curr.size()-1);
        countAll(ind+1,candidates,target,sum,ret,curr); 
    }

    public List<List<Integer>> combinationSum(int[] candidates, int target) {

        List<List<Integer>> ret = new ArrayList<>();
        List<Integer> curr = new ArrayList<>();
        countAll(0,candidates,target,0,ret,curr);
        return ret;    
    }
}



[40. Combination Sum II](https://leetcode.com/problems/combination-sum-ii/)
Solved
Medium

Companies: 
Facebook ✯   Amazon ✯   Reddit ✯   Bloomberg ✯   Oracle ✯  

Given a collection of candidate numbers (candidates) and a target number (target), find all unique combinations in candidates where the candidate numbers sum to target.

Each number in candidates may only be used once in the combination.

Note: The solution set must not contain duplicate combinations.

 

Example 1:

Input: candidates = [10,1,2,7,6,1,5], target = 8
Output: 
[
[1,1,6],
[1,2,5],
[1,7],
[2,6]
]
Example 2:

Input: candidates = [2,5,2,1,2], target = 5
Output: 
[
[1,2,2],
[5]
]
 

Constraints:

1 <= candidates.length <= 100
1 <= candidates[i] <= 50
1 <= target <= 30

Solution:
class Solution {
    public void findAllCombinations(int ind, int[] candidates, int target, int sum,
            List<Integer> curr, List<List<Integer>> ret) {

        int len = candidates.length;

        if(sum == target){
            ret.add(new ArrayList<>(curr));
        }
        for(int i = ind;i<len;i++){
            if(i > ind && candidates[i] == candidates[i-1])
                continue;
            if(sum > target)    
                break;
            curr.add(candidates[i]);
            findAllCombinations(i+1,candidates,target,sum+candidates[i],curr,ret);
            curr.remove(curr.size()-1);
        }
    }

    public List<List<Integer>> combinationSum2(int[] candidates, int target) {

        List<List<Integer>> ret = new ArrayList<>();
        Arrays.sort(candidates);
        findAllCombinations(0, candidates, target, 0, new ArrayList<>(), ret);
        return ret;
    }
}

[90. Subsets II](https://leetcode.com/problems/subsets-ii/)
Solved
Medium

Companies:
 Facebook ✯   Amazon ✯   Bloomberg ✯   Adobe ✯  

Given an integer array nums that may contain duplicates, return all possible subsets (the power set).

The solution set must not contain duplicate subsets. Return the solution in any order.

 

Example 1:

Input: nums = [1,2,2]
Output: [[],[1],[1,2],[1,2,2],[2],[2,2]]
Example 2:

Input: nums = [0]
Output: [[],[0]]
 

Constraints:

1 <= nums.length <= 10
-10 <= nums[i] <= 10

Solution:
class Solution {
    public void findSubSets(int ind,int[] arr,List<Integer> curr,List<List<Integer>> ret){
        ret.add(new ArrayList<>(curr));

        for(int i = ind;i<arr.length;i++){
            if(i > ind && arr[i] == arr[i-1])
                continue;

            curr.add(arr[i]);
            findSubSets(i+1,arr,curr,ret);
            curr.remove(curr.size()-1);
        }
        
    }
    public List<List<Integer>> subsetsWithDup(int[] nums) {

        List<List<Integer>> ret = new ArrayList<>();
        Arrays.sort(nums);
        findSubSets(0,nums,new ArrayList<>(),ret);
        return ret;
        
    }
}


[46. Permutations](https://leetcode.com/problems/permutations/)
Solved
Medium

Companies:
 Amazon ✯   Atlassian ✯   ByteDance ✯   eBay ✯   Garena ✯   GoDaddy   Oracle   Salesforce   SAP   Uber   VMware   Walmart Labs   Yahoo   Facebook   Flipkart   PayTM   Infosys   TCS   Publicis Sapient   BirdEye   Hyundai Mobis   Accolite   Cvent   DTCC   Coalition Tech   LinkedIn   Oyo   Accenture   Barclays   Dunzo   Indiamart   Cognizant   Gray Orange   Thought Works   Google   Microsoft   Apple   Adobe   Bloomberg   Goldman Sachs  

Given an array nums of distinct integers, return all the possible permutations. You can return the answer in any order.

 

Example 1:

Input: nums = [1,2,3]
Output: [[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]
Example 2:

Input: nums = [0,1]
Output: [[0,1],[1,0]]
Example 3:

Input: nums = [1]
Output: [[1]]
 

Constraints:

1 <= nums.length <= 6
-10 <= nums[i] <= 10
All the integers of nums are unique.




Solution:
class Solution {
    public void allCombinations(int[] nums,List<Integer> curr,boolean[] used,List<List<Integer>> ret){
        
        int len = nums.length;
        if(len == curr.size()){
            ret.add(new ArrayList<>(curr));
            return;
        }
        
        for(int i = 0;i<len;i++){
            if(used[i])
                continue;
            used[i] = true;
            curr.add(nums[i]);
            allCombinations(nums,curr,used,ret);
            curr.remove(curr.size()-1);
            used[i] = false;
        }

    }
    public List<List<Integer>> permute(int[] nums) {

        List<List<Integer>> ret = new ArrayList<>();
        boolean[] used = new boolean[nums.length];

        allCombinations(nums,new ArrayList<>(),used,ret);
        return ret;
    }
}

Solution2:
// here we have removed the used array and used the swap technique so that the space complexity for used array is reduced
class Solution {
    public void allCombinations(int ind,int[] nums,List<List<Integer>> ret){
        
        int len = nums.length;
        if(len == ind){
            List<Integer> curr = new ArrayList<>();
            for(int num : nums){
                curr.add(num);
            }
            ret.add(curr);
            return;
        }
        
        for(int i = ind;i<len;i++){

            swap(ind,i,nums);
           
            allCombinations(ind+1,nums,ret);
            swap(i,ind,nums);
        }

    }

    public void swap(int ind, int i, int[] arr) {
        int temp = arr[ind];
        arr[ind] = arr[i];
        arr[i] = temp;

    }

    public List<List<Integer>> permute(int[] nums) {

        List<List<Integer>> ret = new ArrayList<>();
        boolean[] used = new boolean[nums.length];

        allCombinations(0,nums,ret);
        return ret;
    }
}

                                                             ## Strings
[921. Minimum Add to Make Parentheses Valid](https://leetcode.com/problems/minimum-add-to-make-parentheses-valid/)

Medium

Companies:
 Facebook ✯   Microsoft ✯   Amazon ✯   Twitter ✯  

A parentheses string is valid if and only if:

It is the empty string,
It can be written as AB (A concatenated with B), where A and B are valid strings, or
It can be written as (A), where A is a valid string.
You are given a parentheses string s. In one move, you can insert a parenthesis at any position of the string.

For example, if s = "()))", you can insert an opening parenthesis to be "(()))" or a closing parenthesis to be "())))".
Return the minimum number of moves required to make s valid.

 

Example 1:

Input: s = "())"
Output: 1
Example 2:

Input: s = "((("
Output: 3
 

Constraints:

1 <= s.length <= 1000
s[i] is either '(' or ')'.

Solution:
class Solution {
    public int minAddToMakeValid(String s) {

        int openBrac = 0;
        int minAdds = 0;

        for(char ch : s.toCharArray()){
            if(ch == '('){
                openBrac++;
            }
            else{
                if(openBrac > 0)
                    openBrac--;
                else
                    minAdds++;
            }
        }

        return openBrac + minAdds;
    }
}

[451. Sort Characters By Frequency](https://leetcode.com/problems/sort-characters-by-frequency/)

Medium

Companies:
Microsoft ✯   Facebook ✯   Amazon ✯   Bloomberg ✯   Apple ✯  

Given a string s, sort it in decreasing order based on the frequency of the characters. The frequency of a character is the number of times it appears in the string.

Return the sorted string. If there are multiple answers, return any of them.

Example 1:

Input: s = "tree"
Output: "eert"
Explanation: 'e' appears twice while 'r' and 't' both appear once.
So 'e' must appear before both 'r' and 't'. Therefore "eetr" is also a valid answer.
Example 2:

Input: s = "cccaaa"
Output: "aaaccc"
Explanation: Both 'c' and 'a' appear three times, so both "cccaaa" and "aaaccc" are valid answers.
Note that "cacaca" is incorrect, as the same characters must be together.
Example 3:

Input: s = "Aabb"
Output: "bbAa"
Explanation: "bbaA" is also a valid answer, but "Aabb" is incorrect.
Note that 'A' and 'a' are treated as two different characters.
 

Constraints:

1 <= s.length <= 5 * 105
s consists of uppercase and lowercase English letters and digits.

class Solution {
    public String frequencySort(String s) {

        Map<Character, Integer> freqMap = new HashMap<>();
        for (char ch : s.toCharArray()) {
            freqMap.put(ch, freqMap.getOrDefault(ch, 0) + 1);
        }

        List<Character>[] buc = new List[s.length() + 1];

        for (Map.Entry<Character, Integer> mpp : freqMap.entrySet()) {

            int freq = mpp.getValue();
            if (buc[freq] == null) {
                buc[freq] = new ArrayList<>();
            }
            buc[freq].add(mpp.getKey());
        }

        StringBuilder str = new StringBuilder();
        for (int i = buc.length - 1; i >= 0; i--) {
            if (buc[i] != null) {
                for (char c : buc[i]) {
                    str.append(String.valueOf(c).repeat(i));
                }
            }
        }

        return str.toString();
    }
}

[13. Roman to Integer](https://leetcode.com/problems/roman-to-integer/)

Companies:
 Amazon ✯   Adobe ✯   Apple ✯   Google ✯   Bloomberg ✯   Facebook   Microsoft   tiktok   Yahoo  

Hint
Roman numerals are represented by seven different symbols: I, V, X, L, C, D and M.

Symbol       Value
I             1
V             5
X             10
L             50
C             100
D             500
M             1000
For example, 2 is written as II in Roman numeral, just two ones added together. 12 is written as XII, which is simply X + II. The number 27 is written as XXVII, which is XX + V + II.

Roman numerals are usually written largest to smallest from left to right. However, the numeral for four is not IIII. Instead, the number four is written as IV. Because the one is before the five we subtract it making four. The same principle applies to the number nine, which is written as IX. There are six instances where subtraction is used:

I can be placed before V (5) and X (10) to make 4 and 9. 
X can be placed before L (50) and C (100) to make 40 and 90. 
C can be placed before D (500) and M (1000) to make 400 and 900.
Given a roman numeral, convert it to an integer.


Example 1:

Input: s = "III"
Output: 3
Explanation: III = 3.
Example 2:

Input: s = "LVIII"
Output: 58
Explanation: L = 50, V= 5, III = 3.
Example 3:

Input: s = "MCMXCIV"
Output: 1994
Explanation: M = 1000, CM = 900, XC = 90 and IV = 4.
 

Constraints:

1 <= s.length <= 15
s contains only the characters ('I', 'V', 'X', 'L', 'C', 'D', 'M').
It is guaranteed that s is a valid roman numeral in the range [1, 3999].

Solution:
class Solution {
    public int romanToInt(String s) {
        Map<Character, Integer> mp = new HashMap<>();
        mp.put('I', 1);
        mp.put('V', 5);
        mp.put('X', 10);
        mp.put('L', 50);
        mp.put('C', 100);
        mp.put('D', 500);
        mp.put('M', 1000);

        int tot = 0;
        for (int i = 0; i < s.length(); i++) {
            int curr = mp.get(s.charAt(i));

            int next = (i + 1 < s.length()) ? mp.get(s.charAt(i + 1)) : 0;

            if (curr < next)
                tot -= curr;
            else
                tot += curr;
        }
        return tot;
    }
}

[8. String to Integer (atoi)](https://leetcode.com/problems/string-to-integer-atoi/)

Medium
Topics

Companies:
 Facebook ✯   Microsoft ✯   Amazon ✯   Google ✯   Bloomberg ✯   Adobe   Goldman Sachs   Redfin   Apple  

Implement the myAtoi(string s) function, which converts a string to a 32-bit signed integer.

The algorithm for myAtoi(string s) is as follows:

Whitespace: Ignore any leading whitespace (" ").
Signedness: Determine the sign by checking if the next character is '-' or '+', assuming positivity if neither present.
Conversion: Read the integer by skipping leading zeros until a non-digit character is encountered or the end of the string is reached. If no digits were read, then the result is 0.
Rounding: If the integer is out of the 32-bit signed integer range [-231, 231 - 1], then round the integer to remain in the range. Specifically, integers less than -231 should be rounded to -231, and integers greater than 231 - 1 should be rounded to 231 - 1.
Return the integer as the final result.

 

Example 1:

Input: s = "42"

Output: 42

Explanation:

The underlined characters are what is read in and the caret is the current reader position.
Step 1: "42" (no characters read because there is no leading whitespace)
         ^
Step 2: "42" (no characters read because there is neither a '-' nor '+')
         ^
Step 3: "42" ("42" is read in)
           ^
Example 2:

Input: s = " -042"

Output: -42

Explanation:

Step 1: "   -042" (leading whitespace is read and ignored)
            ^
Step 2: "   -042" ('-' is read, so the result should be negative)
             ^
Step 3: "   -042" ("042" is read in, leading zeros ignored in the result)
               ^
Example 3:

Input: s = "1337c0d3"

Output: 1337

Explanation:

Step 1: "1337c0d3" (no characters read because there is no leading whitespace)
         ^
Step 2: "1337c0d3" (no characters read because there is neither a '-' nor '+')
         ^
Step 3: "1337c0d3" ("1337" is read in; reading stops because the next character is a non-digit)
             ^
Example 4:

Input: s = "0-1"

Output: 0

Explanation:

Step 1: "0-1" (no characters read because there is no leading whitespace)
         ^
Step 2: "0-1" (no characters read because there is neither a '-' nor '+')
         ^
Step 3: "0-1" ("0" is read in; reading stops because the next character is a non-digit)
          ^
Example 5:

Input: s = "words and 987"

Output: 0

Explanation:

Reading stops at the first non-digit character 'w'.

Constraints:

0 <= s.length <= 200
s consists of English letters (lower-case and upper-case), digits (0-9), ' ', '+', '-', and '.'.

Solution:
class Solution {
    public int myAtoi(String s) {
        if (s == null || s.length() == 0)
            return 0;
        int i = 0;
        int sign = 1;
        int len = s.length();
        int res = 0;

        while (i < len && s.charAt(i) == ' ')
            i++;

        if (i < len && ((s.charAt(i) == '+') || (s.charAt(i) == '-'))) {
            sign = s.charAt(i) == '+' ? 1 : -1;
            i++;
        }
        while (i < len && Character.isDigit(s.charAt(i))) {
            int digit = s.charAt(i) - '0';
            if (res > (Integer.MAX_VALUE - digit) / 10)
                return (sign == 1) ? Integer.MAX_VALUE : Integer.MIN_VALUE;
            res = res * 10 + digit;
            i++;
        }
        return res * sign;
    }
}




[1614. Maximum Nesting Depth of the Parentheses](https://leetcode.com/problems/maximum-nesting-depth-of-the-parentheses/)

Easy

Companies:
Bloomberg ✯   Facebook ✯  
Hint
Given a valid parentheses string s, return the nesting depth of s. The nesting depth is the maximum number of nested parentheses.

Example 1:

Input: s = "(1+(2*3)+((8)/4))+1"

Output: 3

Explanation:

Digit 8 is inside of 3 nested parentheses in the string.

Example 2:

Input: s = "(1)+((2))+(((3)))"

Output: 3

Explanation:

Digit 3 is inside of 3 nested parentheses in the string.

Example 3:

Input: s = "()(())((()()))"

Output: 3

 

Constraints:

1 <= s.length <= 100
s consists of digits 0-9 and characters '+', '-', '*', '/', '(', and ')'.
It is guaranteed that parentheses expression s is a VPS.

Solution:
class Solution {
    public int maxDepth(String s) {

        int maxDepth = 0;
        int currDepth = 0;

        for(char ch : s.toCharArray()){
            if(ch == '('){
                currDepth++;
            }
            else if(ch == ')'){
                currDepth--;
            }
            maxDepth = Math.max(currDepth,maxDepth);
        }
        return maxDepth;
        
    }
}

[1781. Sum of Beauty of All Substrings](https://leetcode.com/problems/sum-of-beauty-of-all-substrings/)

Medium

Companies:
 Google ✯  
Hint
The beauty of a string is the difference in frequencies between the most frequent and least frequent characters.

For example, the beauty of "abaacc" is 3 - 1 = 2.
Given a string s, return the sum of beauty of all of its substrings.

 

Example 1:

Input: s = "aabcb"
Output: 5
Explanation: The substrings with non-zero beauty are ["aab","aabc","aabcb","abcb","bcb"], each with beauty equal to 1.
Example 2:

Input: s = "aabcbaa"
Output: 17
 

Constraints:

1 <= s.length <= 500
s consists of only lowercase English letters.

Solution:
class Solution {
    public int beautySum(String s) {

        int tot = 0;

        for (int k = 0; k < s.length(); k++) {
            int[] freq = new int[26];
            for (int i = k; i < s.length(); i++) {
                freq[s.charAt(i) - 'a']++;

                int max = 0;
                int min = Integer.MAX_VALUE;

                for (int j = 0; j < 26; j++) {
                    if (freq[j] > 0) {
                        max = Math.max(max, freq[j]);
                        min = Math.min(min, freq[j]);
                    }
                }
                tot += max - min;
            }
        }
        return tot;
    }
}




[5. Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/)

Medium

Companies:
 Amazon ✯   Microsoft ✯   Google ✯   Adobe ✯   Facebook ✯   Apple   Oracle   Bloomberg   Goldman Sachs   Zoho   Accolite   Samsung   MakeMyTrip   Visa   Walmart   Qualcomm   Groupon   Intel   HSBC   Innovaccer   Morgan Stanley   HCL Technologies   Flipkart   JPMorgan Chase   SAP Labs   Intuit   Sprinklr   Acko   Quikr   Accenture   Big Basket   ServiceNow   RxLogix   Commvault   Increff   BYJUS   Nykaa   Daffodil Software   FiftyFive Technologies   Sapient Corporation   Cuemath   Nutanix   MagicPIN   NCR Corporation   Unthinkable Solutions   Nagarro   Jupiter Money   GeeksForGeeks   Biz2   Indiamart   IBM  

Hint
Given a string s, return the longest palindromic substring in s.

Example 1:

Input: s = "babad"
Output: "bab"
Explanation: "aba" is also a valid answer.
Example 2:

Input: s = "cbbd"
Output: "bb"
 

Constraints:

1 <= s.length <= 1000
s consist of only digits and English letters.

Solution:
class Solution {
    private int start,max;
    public String longestPalindrome(String s) {
        int len = s.length();

        for(int i = 0;i<len;i++){
            extendPalindrome(s,i,i);
            extendPalindrome(s,i,i+1);


        }
        return s.substring(start,start+max);  
    }
    public void extendPalindrome(String s,int i,int j){
        while(i >=0 && j<s.length() && s.charAt(i) == s.charAt(j)){
            i--;
            j++;
        }
        if(max < j-i-1){
            start = i+1;
            max = j-i-1;
        }
    }
}

[151. Reverse Words in a String](https://leetcode.com/problems/reverse-words-in-a-string/)

Medium

Companies:
 Microsoft ✯   Apple ✯   LinkedIn ✯   Amazon ✯   Google ✯   Visa  
Given an input string s, reverse the order of the words.

A word is defined as a sequence of non-space characters. The words in s will be separated by at least one space.

Return a string of the words in reverse order concatenated by a single space.

Note that s may contain leading or trailing spaces or multiple spaces between two words. The returned string should only have a single space separating the words. Do not include any extra spaces.

 

Example 1:

Input: s = "the sky is blue"
Output: "blue is sky the"
Example 2:

Input: s = "  hello world  "
Output: "world hello"
Explanation: Your reversed string should not contain leading or trailing spaces.
Example 3:

Input: s = "a good   example"
Output: "example good a"
Explanation: You need to reduce multiple spaces between two words to a single space in the reversed string.
 

Constraints:

1 <= s.length <= 104
s contains English letters (upper-case and lower-case), digits, and spaces ' '.
There is at least one word in s.
 

Follow-up: If the string data type is mutable in your language, can you solve it in-place with O(1) extra space?

Solution:
class Solution {
    public String reverseWords(String s) {

        String[] words = s.trim().split("\\s+");

        StringBuilder str = new StringBuilder();

        for(int i = words.length-1;i >= 0;i--){
            str.append(words[i]).append(" ");
        }
        return str.toString().trim();
    }
}

[1903. Largest Odd Number in String](https://leetcode.com/problems/largest-odd-number-in-string/)

Topics
Companies:
 Amazon ✯   Adobe ✯  
Hint
You are given a string num, representing a large integer. Return the largest-valued odd integer (as a string) that is a non-empty substring of num, or an empty string "" if no odd integer exists.

A substring is a contiguous sequence of characters within a string.

 

Example 1:

Input: num = "52"
Output: "5"
Explanation: The only non-empty substrings are "5", "2", and "52". "5" is the only odd number.
Example 2:

Input: num = "4206"
Output: ""
Explanation: There are no odd numbers in "4206".
Example 3:

Input: num = "35427"
Output: "35427"
Explanation: "35427" is already an odd number.
 

Constraints:

1 <= num.length <= 105
num only consists of digits and does not contain any leading zeros.

Solution:
class Solution {
    public String largestOddNumber(String num) {

        if(num.isEmpty())
            return "";
        
        for(int i = num.length()-1;i>= 0;i--){
            if((num.charAt(i) - '0') % 2 ==1)
                return num.substring(0,i+1);
        }
        return "";
    }
}

[796. Rotate String](https://leetcode.com/problems/rotate-string/)

Companies:
 Zoom ✯   Goldman Sachs ✯   Apple ✯   LinkedIn ✯   Microsoft ✯  

Given two strings s and goal, return true if and only if s can become goal after some number of shifts on s.

A shift on s consists of moving the leftmost character of s to the rightmost position.

For example, if s = "abcde", then it will be "bcdea" after one shift.
 

Example 1:

Input: s = "abcde", goal = "cdeab"
Output: true
Example 2:

Input: s = "abcde", goal = "abced"
Output: false
 

Constraints:

1 <= s.length, goal.length <= 100
s and goal consist of lowercase English letters.

Solution:
class Solution {
    public boolean rotateString(String s, String goal) {
        boolean flag  = true;
        if(s.length() != goal.length())
            flag = false;
        String newString = s+s;
        if(newString.indexOf(goal) == -1)
            flag = false;

        return flag;
        
    }
}

[242. Valid Anagram](https://leetcode.com/problems/valid-anagram/)

Companies:
 Facebook ✯   Bloomberg ✯   Amazon ✯   Spotify ✯   Microsoft ✯   Goldman Sachs   Affirm   Google   Apple  

Given two strings s and t, return true if t is an anagram of s, and false otherwise.

Example 1:

Input: s = "anagram", t = "nagaram"

Output: true

Example 2:

Input: s = "rat", t = "car"

Output: false


Constraints:

1 <= s.length, t.length <= 5 * 104
s and t consist of lowercase English letters.

Solution:
class Solution {
    public boolean isAnagram(String s, String t) {

        if(s.length() != t.length())
            return false;

        int[] chars = new int[26];
        
        for(int i = 0;i<s.length();i++){
            chars[s.charAt(i) - 'a']++;
            chars[t.charAt(i) - 'a']--;
        }

        for(int i = 0;i<chars.length;i++){
            if(chars[i] !=0)
                return false;
        }
        return true;
    }
}






[205. Isomorphic Strings](https://leetcode.com/problems/isomorphic-strings/)

Companies:
 Amazon ✯   LinkedIn ✯   Google ✯  

Given two strings s and t, determine if they are isomorphic.

Two strings s and t are isomorphic if the characters in s can be replaced to get t.

All occurrences of a character must be replaced with another character while preserving the order of characters. No two characters may map to the same character, but a character may map to itself.

Example 1:

Input: s = "egg", t = "add"

Output: true

Explanation:

The strings s and t can be made identical by:

Mapping 'e' to 'a'.
Mapping 'g' to 'd'.
Example 2:

Input: s = "foo", t = "bar"

Output: false

Explanation:

The strings s and t can not be made identical as 'o' needs to be mapped to both 'a' and 'r'.

Example 3:

Input: s = "paper", t = "title"

Output: true

Constraints:

1 <= s.length <= 5 * 104
t.length == s.length
s and t consist of any valid ascii character.

Solution:
class Solution {
    public boolean isIsomorphic(String s, String t) {
        
        Map<Character,Character> mpp = new HashMap<>();
        Map<Character,Character> mpp2 = new HashMap<>();


        for(int i =0;i<s.length();i++){
            if(mpp.containsKey(s.charAt(i))){
                if(mpp.get(s.charAt(i)) != t.charAt(i))
                    return false;
            }
            else if(mpp2.containsKey(t.charAt(i))){
                if(mpp2.get(t.charAt(i)) != s.charAt(i))
                    return false;
            }
            else{
                mpp.put(s.charAt(i),t.charAt(i));
                mpp2.put(t.charAt(i),s.charAt(i));
            }
        }
        return true;
    }
}


[14. Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/)
Solved

Companies:
 Facebook ✯   Apple ✯   Google ✯   Adobe ✯   Amazon ✯   Microsoft   Bloomberg   Uber   Quora   SAP  

Write a function to find the longest common prefix string amongst an array of strings.

If there is no common prefix, return an empty string "".

Example 1:

Input: strs = ["flower","flow","flight"]
Output: "fl"
Example 2:

Input: strs = ["dog","racecar","car"]
Output: ""
Explanation: There is no common prefix among the input strings.

Constraints:

1 <= strs.length <= 200
0 <= strs[i].length <= 200
strs[i] consists of only lowercase English letters if it is non-empty.

Solution:
class Solution {
    public String longestCommonPrefix(String[] strs) {
        if(strs == null || strs.length == 0)
            return "";
        String prefix = strs[0];

        for(int i = 1;i<strs.length;i++){
            while(!strs[i].startsWith(prefix)){
                prefix = prefix.substring(0,prefix.length()-1);
                if(prefix.isEmpty())
                    return "";
            }
        }
        return prefix;   
    }
}


[38. Count and Say](https://leetcode.com/problems/count-and-say/)

Medium

Companies:
 Facebook ✯   Google ✯   Amazon ✯   Apple ✯   Adobe ✯   Walmart Global Tech   eBay  

Hint
The count-and-say sequence is a sequence of digit strings defined by the recursive formula:

countAndSay(1) = "1"
countAndSay(n) is the run-length encoding of countAndSay(n - 1).
[Run-length encoding](http://en.wikipedia.org/wiki/Run-length_encoding) (RLE) is a string compression method that works by replacing consecutive identical characters (repeated 2 or more times) with the concatenation of the character and the number marking the count of the characters (length of the run). For example, to compress the string "3322251" we replace "33" with "23", replace "222" with "32", replace "5" with "15" and replace "1" with "11". Thus the compressed string becomes "23321511".

Given a positive integer n, return the nth element of the count-and-say sequence.

 

Example 1:

Input: n = 4

Output: "1211"

Explanation:

countAndSay(1) = "1"
countAndSay(2) = RLE of "1" = "11"
countAndSay(3) = RLE of "11" = "21"
countAndSay(4) = RLE of "21" = "1211"
Example 2:

Input: n = 1

Output: "1"

Explanation:

This is the base case.

Constraints:

1 <= n <= 30
 

Follow up: Could you solve it iteratively?

Solution:
class Solution {
    public String countAndSay(int n) {

        if(n == 1) return "1";

        String result = "1";        
        for(int i = 2;i<=n;i++){
            int count = 1;
            char prev = result.charAt(0);
            StringBuilder sb = new StringBuilder();

            for(int j = 1;j < result.length();j++){
                if(result.charAt(j) == prev){
                    count++;
                }
                else{
                    sb.append(count).append(prev);
                    prev = result.charAt(j);
                    count = 1;
                }
            }
            sb.append(count).append(prev);
            result = sb.toString();
        }
        return result;
    }
}


[214. Shortest Palindrome](https://leetcode.com/problems/shortest-palindrome/)

Hard

Companies:
 Bloomberg ✯   Microsoft ✯   Apple ✯   eBay ✯ 
 
You are given a string s. You can convert s to a palindrome by adding characters in front of it.

Return the shortest palindrome you can find by performing this transformation.

Example 1:

Input: s = "aacecaaa"
Output: "aaacecaaa"
Example 2:

Input: s = "abcd"
Output: "dcbabcd"
 

Constraints:

0 <= s.length <= 5 * 104
s consists of lowercase English letters only.

Solution:
class Solution {
    public String shortestPalindrome(String s) {

        int[] lps = computeLps(s+'#'+new StringBuilder(s).reverse().toString());

        String suffix = s.substring(lps[lps.length-1]);
        String prefix = new StringBuffer(suffix).reverse().toString();

        return prefix+s;
    }

    public int[] computeLps(String s){
        int len = 0;
        int[] lps = new int[s.length()];
        for(int i =1;i<s.length();){
            if(s.charAt(i) == s.charAt(len)){
                len++;
                lps[i] =len;
                i++;
            }
            else{
                if(len != 0){
                    len = lps[len-1];
                }
                else{
                    lps[i] = 0;
                    i++;
                }
            }
        }
        return lps;
    }  
}


[1392. Longest Happy Prefix](https://leetcode.com/problems/longest-happy-prefix/)
Solved
Hard

Companies:
 Amazon ✯  
Hint
A string is called a happy prefix if is a non-empty prefix which is also a suffix (excluding itself).

Given a string s, return the longest happy prefix of s. Return an empty string "" if no such prefix exists.

 

Example 1:

Input: s = "level"
Output: "l"
Explanation: s contains 4 prefix excluding itself ("l", "le", "lev", "leve"), and suffix ("l", "el", "vel", "evel"). The largest prefix which is also suffix is given by "l".
Example 2:

Input: s = "ababab"
Output: "abab"
Explanation: "abab" is the largest prefix which is also suffix. They can overlap in the original string.
 

Constraints:

1 <= s.length <= 105
s contains only lowercase English letters.

Solution:
class Solution {
    public String longestPrefix(String s) {
        int length = s.length();
        int[] lps = new int[length];
        lps[0] = 0;
        int len = 0;

        for (int i = 1; i < length;) {
            if (s.charAt(i) == s.charAt(len)) {
                len++;
                lps[i] = len;
                i++;
            } else {
                if (len != 0) {
                    len = lps[len - 1];
                } else {
                    lps[i] = 0;
                    i++;
                }
            }
        }
        return s.substring(0, lps[length - 1]);
    }
}


[1021. Remove Outermost Parentheses](https://leetcode.com/problems/remove-outermost-parentheses/)
Solved

Companies:
 Microsoft ✯  
Hint
A valid parentheses string is either empty "", "(" + A + ")", or A + B, where A and B are valid parentheses strings, and + represents string concatenation.

For example, "", "()", "(())()", and "(()(()))" are all valid parentheses strings.
A valid parentheses string s is primitive if it is nonempty, and there does not exist a way to split it into s = A + B, with A and B nonempty valid parentheses strings.

Given a valid parentheses string s, consider its primitive decomposition: s = P1 + P2 + ... + Pk, where Pi are primitive valid parentheses strings.

Return s after removing the outermost parentheses of every primitive string in the primitive decomposition of s.

 

Example 1:

Input: s = "(()())(())"
Output: "()()()"
Explanation: 
The input string is "(()())(())", with primitive decomposition "(()())" + "(())".
After removing outer parentheses of each part, this is "()()" + "()" = "()()()".
Example 2:

Input: s = "(()())(())(()(()))"
Output: "()()()()(())"
Explanation: 
The input string is "(()())(())(()(()))", with primitive decomposition "(()())" + "(())" + "(()(()))".
After removing outer parentheses of each part, this is "()()" + "()" + "()(())" = "()()()()(())".
Example 3:

Input: s = "()()"
Output: ""
Explanation: 
The input string is "()()", with primitive decomposition "()" + "()".
After removing outer parentheses of each part, this is "" + "" = "".
 

Constraints:

1 <= s.length <= 105
s[i] is either '(' or ')'.
s is a valid parentheses string.


Solution:
class Solution {
    public String removeOuterParentheses(String s) {
        int count = 0;
        StringBuilder str  = new StringBuilder();
        for(int i = 0;i<s.length();i++){
            if(s.charAt(i) == '('){
                if(count > 0) str.append('(');
                count++;
            }
            else{
                count--;
                if(count > 0) str.append(')');
            }
        }
        return str.toString();
    }
}

[686. Repeated String Match](https://leetcode.com/problems/repeated-string-match/)
Medium

Companies:
 Google ✯  
Given two strings a and b, return the minimum number of times you should repeat string a so that string b is a substring of it. If it is impossible for b​​​​​​ to be a substring of a after repeating it, return -1.

Notice: string "abc" repeated 0 times is "", repeated 1 time is "abc" and repeated 2 times is "abcabc".


Example 1:

Input: a = "abcd", b = "cdabcdab"
Output: 3
Explanation: We return 3 because by repeating a three times "abcdabcdabcd", b is a substring of it.
Example 2:

Input: a = "a", b = "aa"
Output: 2
 

Constraints:

1 <= a.length, b.length <= 104
a and b consist of lowercase English letters.

Solution:
class Solution {
    public int repeatedStringMatch(String a, String b) {
        int base = 256;
        int mod = 1000000007;

        int m = b.length();
        int n = a.length();

        StringBuilder sb = new StringBuilder();
        int repeat = 0;
        while (sb.length() < m) {
            sb.append(a);
            repeat++;
        }

        String repeated = sb.toString();
        if (rabinKarp(repeated, b, base, mod)) return repeat;

        repeated += a;
        if (rabinKarp(repeated, b, base, mod)) return repeat + 1;

        return -1;
    }

    private boolean rabinKarp(String text, String pattern, int base, int mod) {
        int m = pattern.length();
        int n = text.length();
        if (m > n) return false;

        long patternHash = 0, textHash = 0, h = 1;

        for (int i = 0; i < m - 1; i++) {
            h = (h * base) % mod;
        }

        for (int i = 0; i < m; i++) {
            patternHash = (patternHash * base + pattern.charAt(i)) % mod;
            textHash = (textHash * base + text.charAt(i)) % mod;
        }

        for (int i = 0; i <= n - m; i++) {
            if (patternHash == textHash &&
                text.substring(i, i + m).equals(pattern)) {
                return true;
            }
            if (i < n - m) {
                textHash = (textHash - text.charAt(i) * h % mod + mod) % mod;
                textHash = (textHash * base + text.charAt(i + m)) % mod;
            }
        }

        return false;
    }
}


[28. Find the Index of the First Occurrence in a String](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/)
Solved

Companies:
 Google ✯   Meta ✯   Amazon ✯   Microsoft ✯   Qualcomm ✯  

Given two strings needle and haystack, return the index of the first occurrence of needle in haystack, or -1 if needle is not part of haystack.

Example 1:

Input: haystack = "sadbutsad", needle = "sad"
Output: 0
Explanation: "sad" occurs at index 0 and 6.
The first occurrence is at index 0, so we return 0.
Example 2:

Input: haystack = "leetcode", needle = "leeto"
Output: -1
Explanation: "leeto" did not occur in "leetcode", so we return -1.
 
Constraints:

1 <= haystack.length, needle.length <= 104
haystack and needle consist of only lowercase English characters.

Solution:
class Solution {
    public int strStr(String haystack, String needle) {
        return haystack.indexOf(needle);
    }
}

[214. Shortest Palindrome](https://leetcode.com/problems/shortest-palindrome/)

Hard

Companies:
 Bloomberg ✯   Microsoft ✯   Apple ✯   eBay ✯  
You are given a string s. You can convert s to a palindrome by adding characters in front of it.

Return the shortest palindrome you can find by performing this transformation.

Example 1:

Input: s = "aacecaaa"
Output: "aaacecaaa"
Example 2:

Input: s = "abcd"
Output: "dcbabcd"
 

Constraints:

0 <= s.length <= 5 * 104
s consists of lowercase English letters only.

Solution:
class Solution {
    public String shortestPalindrome(String s) {

        int[] lps = computeLps(s+'#'+new StringBuilder(s).reverse().toString());

        String suffix = s.substring(lps[lps.length-1]);
        String prefix = new StringBuffer(suffix).reverse().toString();

        return prefix+s;
    }

    public int[] computeLps(String s){
        int len = 0;
        int[] lps = new int[s.length()];
        for(int i =1;i<s.length();){
            if(s.charAt(i) == s.charAt(len)){
                len++;
                lps[i] =len;
                i++;
            }
            else{
                if(len != 0){
                    len = lps[len-1];
                }
                else{
                    lps[i] = 0;
                    i++;
                }
            }
        }
        return lps;
    }
}

                                                                     ## Heaps

[215. Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/)
Solved
Medium

Companies:
 Facebook ✯   VMWare ✯   Accolite ✯   Snapdeal ✯   Hike ✯   ABCO   Cisco   Amazon   Apple   ByteDance   eBay   Expedia   Oracle   Salesforce   Spotify   Walmart Labs   LinkedIn   Samsung   Infosys   JP Morgan   Paypal   McKinsey & Company   Intuit   TCS   Accenture   Sprinklr   OYO   Optum   Microsoft   Hexaware Technologies   Uber   Pristyn Care   GreenCloud   Sysvin   Alibaba   Times Internet   Newgen Software   Travclan   Google   DealShare.in   Silicon Labs   Bloomberg   Adobe   tiktok   Goldman Sachs  
Given an integer array nums and an integer k, return the kth largest element in the array.

Note that it is the kth largest element in the sorted order, not the kth distinct element.

Can you solve it without sorting?

 

Example 1:

Input: nums = [3,2,1,5,6,4], k = 2
Output: 5
Example 2:

Input: nums = [3,2,3,1,2,4,5,5,6], k = 4
Output: 4
 

Constraints:

1 <= k <= nums.length <= 105
-104 <= nums[i] <= 104

Solution:
class Solution {
    public int findKthLargest(int[] nums, int k) {

        PriorityQueue<Integer> que = new PriorityQueue<>();

        for(int num : nums){
            que.add(num);
            if(que.size() > k)
                que.poll();
        }
        return que.peek();
    }
}


[846. Hand of Straights](https://leetcode.com/problems/hand-of-straights/)
Solved
Medium

Companies:
 Google ✯  
Alice has some number of cards and she wants to rearrange the cards into groups so that each group is of size groupSize, and consists of groupSize consecutive cards.

Given an integer array hand where hand[i] is the value written on the ith card and an integer groupSize, return true if she can rearrange the cards, or false otherwise.

 

Example 1:

Input: hand = [1,2,3,6,2,3,4,7,8], groupSize = 3
Output: true
Explanation: Alice's hand can be rearranged as [1,2,3],[2,3,4],[6,7,8]
Example 2:

Input: hand = [1,2,3,4,5], groupSize = 4
Output: false
Explanation: Alice's hand can not be rearranged into groups of 4.

 

Constraints:

1 <= hand.length <= 104
0 <= hand[i] <= 109
1 <= groupSize <= hand.length
 

Note: This question is the same as 1296: https://leetcode.com/problems/divide-array-in-sets-of-k-consecutive-numbers/

Solution:
import java.util.Map;
import java.util.TreeMap;

class Solution {
    public boolean isNStraightHand(int[] hand, int groupSize) {
        if (hand.length % groupSize != 0) return false; // Check if division is possible
        
        Map<Integer, Integer> countMap = new TreeMap<>(); // TreeMap keeps keys sorted
        
        // Count frequency of each card
        for (int card : hand) {
            countMap.put(card, countMap.getOrDefault(card, 0) + 1);
        }

        // Try to form groups
        for (int card : countMap.keySet()) {
            int freq = countMap.get(card);
            if (freq > 0) { // If this card is still available
                // Try to form a sequence of groupSize
                for (int i = 0; i < groupSize; i++) {
                    if (countMap.getOrDefault(card + i, 0) < freq) {
                        return false; // Not enough cards to form a sequence
                    }
                    countMap.put(card + i, countMap.get(card + i) - freq); // Reduce count
                }
            }
        }
        return true;
    }
}

[621. Task Scheduler](https://leetcode.com/problems/task-scheduler/)

Medium
Companies:
 Facebook ✯   Amazon ✯   Uber ✯   Rubrik ✯   Microsoft ✯ 
Hint
You are given an array of CPU tasks, each labeled with a letter from A to Z, and a number n. Each CPU interval can be idle or allow the completion of one task. Tasks can be completed in any order, but there's a constraint: there has to be a gap of at least n intervals between two tasks with the same label.

Return the minimum number of CPU intervals required to complete all tasks.

 

Example 1:

Input: tasks = ["A","A","A","B","B","B"], n = 2

Output: 8

Explanation: A possible sequence is: A -> B -> idle -> A -> B -> idle -> A -> B.

After completing task A, you must wait two intervals before doing A again. The same applies to task B. In the 3rd interval, neither A nor B can be done, so you idle. By the 4th interval, you can do A again as 2 intervals have passed.

Example 2:

Input: tasks = ["A","C","A","B","D","B"], n = 1

Output: 6

Explanation: A possible sequence is: A -> B -> C -> D -> A -> B.

With a cooling interval of 1, you can repeat a task after just one other task.

Example 3:

Input: tasks = ["A","A","A", "B","B","B"], n = 3

Output: 10

Explanation: A possible sequence is: A -> B -> idle -> idle -> A -> B -> idle -> idle -> A -> B.

There are only two types of tasks, A and B, which need to be separated by 3 intervals. This leads to idling twice between repetitions of these tasks.

 

Constraints:

1 <= tasks.length <= 104
tasks[i] is an uppercase English letter.
0 <= n <= 100

Solution:
class Solution {

    // this is just copied solution please debug it to understand
    public int leastInterval(char[] tasks, int n) {
        int[] freq = new int[26];
        for(char ch : tasks){
            freq[ch-'A']++;
        }

        PriorityQueue<Integer> pq = new PriorityQueue<>(Collections.reverseOrder());

        for(int i = 0;i<26;i++){
            if(freq[i] > 0)
                pq.offer(freq[i]);
        }
        int time = 0;
        while(!pq.isEmpty()){
            int cycle = n +1;
            List<Integer> lst = new ArrayList<>();
            int taskCount = 0;
            while(cycle-- > 0 && !pq.isEmpty()){
                int currentFreq = pq.poll();
                if(currentFreq > 1){
                    lst.add(currentFreq-1);
                }
                taskCount++;
            }
            lst.forEach(pq::offer);
            time += (pq.isEmpty() ? taskCount : n+1);
        }
        return time;  
    }
}

[355. Design Twitter](https://leetcode.com/problems/design-twitter/)

Medium

Companies:
 Google ✯   Amazon ✯   Walmart Global Tech ✯  

Design a simplified version of Twitter where users can post tweets, follow/unfollow another user, and is able to see the 10 most recent tweets in the user's news feed.

Implement the Twitter class:

Twitter() Initializes your twitter object.
void postTweet(int userId, int tweetId) Composes a new tweet with ID tweetId by the user userId. Each call to this function will be made with a unique tweetId.
List<Integer> getNewsFeed(int userId) Retrieves the 10 most recent tweet IDs in the user's news feed. Each item in the news feed must be posted by users who the user followed or by the user themself. Tweets must be ordered from most recent to least recent.
void follow(int followerId, int followeeId) The user with ID followerId started following the user with ID followeeId.
void unfollow(int followerId, int followeeId) The user with ID followerId started unfollowing the user with ID followeeId.
 

Example 1:

Input
["Twitter", "postTweet", "getNewsFeed", "follow", "postTweet", "getNewsFeed", "unfollow", "getNewsFeed"]
[[], [1, 5], [1], [1, 2], [2, 6], [1], [1, 2], [1]]
Output
[null, null, [5], null, null, [6, 5], null, [5]]

Explanation
Twitter twitter = new Twitter();
twitter.postTweet(1, 5); // User 1 posts a new tweet (id = 5).
twitter.getNewsFeed(1);  // User 1's news feed should return a list with 1 tweet id -> [5]. return [5]
twitter.follow(1, 2);    // User 1 follows user 2.
twitter.postTweet(2, 6); // User 2 posts a new tweet (id = 6).
twitter.getNewsFeed(1);  // User 1's news feed should return a list with 2 tweet ids -> [6, 5]. Tweet id 6 should precede tweet id 5 because it is posted after tweet id 5.
twitter.unfollow(1, 2);  // User 1 unfollows user 2.
twitter.getNewsFeed(1);  // User 1's news feed should return a list with 1 tweet id -> [5], since user 1 is no longer following user 2.
 

Constraints:

1 <= userId, followerId, followeeId <= 500
0 <= tweetId <= 104
All the tweets have unique IDs.
At most 3 * 104 calls will be made to postTweet, getNewsFeed, follow, and unfollow.
A user cannot follow himself.

Solution:
import java.util.*;

class Twitter {
    private static int timeStamp = 0;
    private Map<Integer, List<Tweet>> userTweets;
    private Map<Integer, Set<Integer>> followers;

    private class Tweet {
        int tweetId;
        int time;
        
        Tweet(int tweetId, int time) {
            this.tweetId = tweetId;
            this.time = time;
        }
    }

    public Twitter() {
        userTweets = new HashMap<>();
        followers = new HashMap<>();
    }

    public void postTweet(int userId, int tweetId) {
        userTweets.putIfAbsent(userId, new ArrayList<>());
        userTweets.get(userId).add(new Tweet(tweetId, timeStamp++));
    }

    public List<Integer> getNewsFeed(int userId) {
        PriorityQueue<Tweet> pq = new PriorityQueue<>((a, b) -> b.time - a.time);
        Set<Integer> followees = followers.getOrDefault(userId, new HashSet<>());
        followees.add(userId); // Add self to get own tweets

        for (int followeeId : followees) {
            List<Tweet> tweets = userTweets.getOrDefault(followeeId, new ArrayList<>());
            for (Tweet tweet : tweets) {
                pq.offer(tweet);
            }
        }

        List<Integer> feed = new ArrayList<>();
        int count = 0;
        while (!pq.isEmpty() && count < 10) {
            feed.add(pq.poll().tweetId);
            count++;
        }

        return feed;
    }

    public void follow(int followerId, int followeeId) {
        if (followerId == followeeId) return; // Can't follow self
        followers.putIfAbsent(followerId, new HashSet<>());
        followers.get(followerId).add(followeeId);
    }

    public void unfollow(int followerId, int followeeId) {
        if (followers.containsKey(followerId)) {
            followers.get(followerId).remove(followeeId);
        }
    }
}

[703. Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/)

Companies:
 Amazon ✯   Google ✯   Adobe ✯   Facebook ✯   LinkedIn ✯  
You are part of a university admissions office and need to keep track of the kth highest test score from applicants in real-time. This helps to determine cut-off marks for interviews and admissions dynamically as new applicants submit their scores.

You are tasked to implement a class which, for a given integer k, maintains a stream of test scores and continuously returns the kth highest test score after a new score has been submitted. More specifically, we are looking for the kth highest score in the sorted list of all scores.

Implement the KthLargest class:

KthLargest(int k, int[] nums) Initializes the object with the integer k and the stream of test scores nums.
int add(int val) Adds a new test score val to the stream and returns the element representing the kth largest element in the pool of test scores so far.
 

Example 1:

Input:
["KthLargest", "add", "add", "add", "add", "add"]
[[3, [4, 5, 8, 2]], [3], [5], [10], [9], [4]]

Output: [null, 4, 5, 5, 8, 8]

Explanation:

KthLargest kthLargest = new KthLargest(3, [4, 5, 8, 2]);
kthLargest.add(3); // return 4
kthLargest.add(5); // return 5
kthLargest.add(10); // return 5
kthLargest.add(9); // return 8
kthLargest.add(4); // return 8

Example 2:

Input:
["KthLargest", "add", "add", "add", "add"]
[[4, [7, 7, 7, 7, 8, 3]], [2], [10], [9], [9]]

Output: [null, 7, 7, 7, 8]

Explanation:

KthLargest kthLargest = new KthLargest(4, [7, 7, 7, 7, 8, 3]);
kthLargest.add(2); // return 7
kthLargest.add(10); // return 7
kthLargest.add(9); // return 7
kthLargest.add(9); // return 8
 

Constraints:

0 <= nums.length <= 104
1 <= k <= nums.length + 1
-104 <= nums[i] <= 104
-104 <= val <= 104
At most 104 calls will be made to add.

Solution:






















[295. Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/)

Hard

Companies:

 Samsung ✯   Amazon ✯   Google ✯   Apple ✯   Bloomberg ✯   Microsoft   IXL   ServiceNow   Uber   Intuit   Facebook   Indeed   LinkedIn   Spotify   Walmart Global Tech   VMware   Citadel   Nvidia   Paypal   Zoom   ByteDance   Twitter   Goldman Sachs   Adobe   eBay   Airbnb   Oracle   Salesforce   Expedia   Akuna Capital   Twilio   DoorDash   TikTok   DE Shaw India  
The median is the middle value in an ordered integer list. If the size of the list is even, there is no middle value, and the median is the mean of the two middle values.

For example, for arr = [2,3,4], the median is 3.
For example, for arr = [2,3], the median is (2 + 3) / 2 = 2.5.
Implement the MedianFinder class:

MedianFinder() initializes the MedianFinder object.
void addNum(int num) adds the integer num from the data stream to the data structure.
double findMedian() returns the median of all elements so far. Answers within 10-5 of the actual answer will be accepted.
 

Example 1:

Input
["MedianFinder", "addNum", "addNum", "findMedian", "addNum", "findMedian"]
[[], [1], [2], [], [3], []]
Output
[null, null, null, 1.5, null, 2.0]

Explanation
MedianFinder medianFinder = new MedianFinder();
medianFinder.addNum(1);    // arr = [1]
medianFinder.addNum(2);    // arr = [1, 2]
medianFinder.findMedian(); // return 1.5 (i.e., (1 + 2) / 2)
medianFinder.addNum(3);    // arr[1, 2, 3]
medianFinder.findMedian(); // return 2.0
 

Constraints:

-105 <= num <= 105
There will be at least one element in the data structure before calling findMedian.
At most 5 * 104 calls will be made to addNum and findMedian.
 

Follow up:

If all integer numbers from the stream are in the range [0, 100], how would you optimize your solution?
If 99% of all integer numbers from the stream are in the range [0, 100], how would you optimize your solution?

Solution:
class MedianFinder {

    List<Integer> lst;
    double val = 0;

    public MedianFinder() {
        lst = new ArrayList<>();
    }
    
    public void addNum(int num) {
        int ind = Collections.binarySearch(lst,num);
        if(ind < 0)
            ind = -ind-1;
        lst.add(ind,num);

    }
    
    public double findMedian() {

        int n = lst.size();
        
        if(lst.size() % 2 == 0)
            return (lst.get((n-1)/2) + lst.get(n/2))/2.0;

        return (double)lst.get(lst.size() / 2);
    }
}

/**
 * Your MedianFinder object will be instantiated and called as such:
 * MedianFinder obj = new MedianFinder();
 * obj.addNum(num);
 * double param_2 = obj.findMedian();
 */



                                                             ##Greedy
[455. Assign Cookies](https://leetcode.com/problems/assign-cookies/)

Topics:

 Apple ✯  
Companies
Assume you are an awesome parent and want to give your children some cookies. But, you should give each child at most one cookie.

Each child i has a greed factor g[i], which is the minimum size of a cookie that the child will be content with; and each cookie j has a size s[j]. If s[j] >= g[i], we can assign the cookie j to the child i, and the child i will be content. Your goal is to maximize the number of your content children and output the maximum number.

 

Example 1:

Input: g = [1,2,3], s = [1,1]
Output: 1
Explanation: You have 3 children and 2 cookies. The greed factors of 3 children are 1, 2, 3. 
And even though you have 2 cookies, since their size is both 1, you could only make the child whose greed factor is 1 content.
You need to output 1.
Example 2:

Input: g = [1,2], s = [1,2,3]
Output: 2
Explanation: You have 2 children and 3 cookies. The greed factors of 2 children are 1, 2. 
You have 3 cookies and their sizes are big enough to gratify all of the children, 
You need to output 2.
 

Constraints:

1 <= g.length <= 3 * 104
0 <= s.length <= 3 * 104
1 <= g[i], s[j] <= 231 - 1

Solution:
class Solution {
    public int findContentChildren(int[] g, int[] s) {
        int gridS = g.length;
        int sizeS = s.length;

        Arrays.sort(g);
        Arrays.sort(s);

        int l = 0;
        
        int r = 0;
        
        int count = 0;
        while(l < gridS && r < sizeS){
            if(g[l] <= s[r]){               
                count++;
                l++;
                r++;               
            }
            else
                r++;
        }
        return count;    
    }
}

Fractional Knapsack
Difficulty: Medium
Accuracy: 32.46%
Companies:
[Microsoft]

Given two arrays, val[] and wt[], representing the values and weights of items, and an integer capacity representing the maximum weight a knapsack can hold, determine the maximum total value that can be achieved by putting items in the knapsack. You are allowed to break items into fractions if necessary.
Return the maximum value as a double, rounded to 6 decimal places.

Examples :

Input: val[] = [60, 100, 120], wt[] = [10, 20, 30], capacity = 50
Output: 240.000000
Explanation: Take the item with value 60 and weight 10, value 100 and weight 20 and split the third item with value 120 and weight 30, to fit it into weight 20. so it becomes (120/30)*20=80, so the total value becomes 60+100+80.0=240.0 Thus, total maximum value of item we can have is 240.00 from the given capacity of sack. 
Input: val[] = [60, 100], wt[] = [10, 20], capacity = 50
Output: 160.000000
Explanation: Take both the items completely, without breaking. Total maximum value of item we can have is 160.00 from the given capacity of sack.
Input: val[] = [10, 20, 30], wt[] = [5, 10, 15], capacity = 100
Output: 60.000000
Explanation: In this case, the knapsack capacity exceeds the combined weight of all items (5 + 10 + 15 = 30). Therefore, we can take all items completely, yielding a total maximum value of 10 + 20 + 30 = 60.000000.
Constraints:
1 <= val.size=wt.size <= 105
1 <= capacity <= 109
1 <= val[i], wt[i] <= 104

solution:

 class Pair<U, V> {
    public U first;
    public V second;

    public Pair(U first, V second) {
        this.first = first;
        this.second = second;
    }
}
// User function Template for Java
class Solution {
    // Function to get the maximum total value in the knapsack.
    double fractionalKnapsack(List<Integer> val, List<Integer> wt, int capacity) {
        // code here
        PriorityQueue<Pair<Double,Pair<Integer,Integer>>> pq = new PriorityQueue<>(
            (a,b)-> Double.compare(b.first,a.first)
        );
        int n = val.size();
        for(int i=0;i<n;i++){
            double x = (double) val.get(i)/wt.get(i);
            pq.offer(new Pair(x,new Pair(val.get(i),wt.get(i))));
        }
        double ans =0;
        while(!pq.isEmpty() && capacity>0){
             Pair<Double, Pair<Integer, Integer>> item = pq.poll();
            double u = item.first;
            int value = item.second.first;
            int weight = item.second.second;
            if(capacity>=weight){
                capacity = capacity-weight;
                ans += value;
                
            }
            else{
                ans+=  u* capacity;
                capacity=0;
            }
        }
        return ans;
    }
}

[322. Coin Change](https://leetcode.com/problems/coin-change/)
Solved
Medium
Topics
Companies
You are given an integer array coins representing coins of different denominations and an integer amount representing a total amount of money.

Return the fewest number of coins that you need to make up that amount. If that amount of money cannot be made up by any combination of the coins, return -1.

You may assume that you have an infinite number of each kind of coin.

 

Example 1:

Input: coins = [1,2,5], amount = 11
Output: 3
Explanation: 11 = 5 + 5 + 1
Example 2:

Input: coins = [2], amount = 3
Output: -1
Example 3:

Input: coins = [1], amount = 0
Output: 0
 

Constraints:

1 <= coins.length <= 12
1 <= coins[i] <= 231 - 1
0 <= amount <= 104[322. Coin Change](https://leetcode.com/problems/coin-change/)

Medium
Topics
Companies:

 Amazon ✯   Microsoft ✯   Google ✯   Mathworks ✯   Bloomberg ✯   Facebook   Yahoo   Goldman Sachs 

You are given an integer array coins representing coins of different denominations and an integer amount representing a total amount of money.

Return the fewest number of coins that you need to make up that amount. If that amount of money cannot be made up by any combination of the coins, return -1.

You may assume that you have an infinite number of each kind of coin.

 

Example 1:

Input: coins = [1,2,5], amount = 11
Output: 3
Explanation: 11 = 5 + 5 + 1
Example 2:

Input: coins = [2], amount = 3
Output: -1
Example 3:

Input: coins = [1], amount = 0
Output: 0
 

Constraints:

1 <= coins.length <= 12
1 <= coins[i] <= 231 - 1
0 <= amount <= 104

Solution:
class Solution {
    public int coinCount(int[] coins,int ind,int amount,int[][] dp){
        if(ind == 0){
            if(amount % coins[0] == 0) return amount / coins[0];
            else return (int) Math.pow(10, 9);
        }

        if(dp[ind][amount] != -1)
            return dp[ind][amount];
            
        int not = 0+ coinCount(coins,ind-1,amount,dp);
        int take = (int) Math.pow(10, 9);
        if(coins[ind]<= amount){
            take = 1 + coinCount(coins,ind,amount-coins[ind],dp);
        }
        int min = Math.min(not,take);
        dp[ind][amount] = min;
        return min;
    }
    public int coinChange(int[] coins, int amount) {        
        int n = coins.length;

        if(amount == 0)
            return 0;
        if(n == 1)
            return amount % coins[0] == 0 ? amount / coins[0] : -1;

        int[][] dp = new int[n][amount+1];
        for(int[] it : dp)
            Arrays.fill(it,-1);
        int result = coinCount(coins,n-1,amount,dp);
        return result >= Math.pow(10,9) ? -1: result;
    }
}

[860. Lemonade Change](https://leetcode.com/problems/lemonade-change/)
Solved
Easy
Topics
Companies:
 Atlassian ✯   Amazon ✯   Apple ✯  
At a lemonade stand, each lemonade costs $5. Customers are standing in a queue to buy from you and order one at a time (in the order specified by bills). Each customer will only buy one lemonade and pay with either a $5, $10, or $20 bill. You must provide the correct change to each customer so that the net transaction is that the customer pays $5.

Note that you do not have any change in hand at first.

Given an integer array bills where bills[i] is the bill the ith customer pays, return true if you can provide every customer with the correct change, or false otherwise.

 

Example 1:

Input: bills = [5,5,5,10,20]
Output: true
Explanation: 
From the first 3 customers, we collect three $5 bills in order.
From the fourth customer, we collect a $10 bill and give back a $5.
From the fifth customer, we give a $10 bill and a $5 bill.
Since all customers got correct change, we output true.
Example 2:

Input: bills = [5,5,10,10,20]
Output: false
Explanation: 
From the first two customers in order, we collect two $5 bills.
For the next two customers in order, we collect a $10 bill and give back a $5 bill.
For the last customer, we can not give the change of $15 back because we only have two $10 bills.
Since not every customer received the correct change, the answer is false.
 

Constraints:

1 <= bills.length <= 105
bills[i] is either 5, 10, or 20.

Solution:
class Solution {
    public boolean lemonadeChange(int[] bills) {
        int five = 0,ten=0,twnty = 0;

        for(int i = 0;i<bills.length;i++){
            if(bills[i] == 5){
                five += 1;
            }
            else if(bills[i] == 10){
                if(five >=1){
                    ten += 1;
                    five -= 1;
                }
                else 
                    return false;
            }
            else{
                if(ten >=1 && five >=1){
                    ten -= 1;
                    five -= 1;
                }
                else if(five >= 3)
                    five -= 3;
                else 
                    return false;
            }
        }
        return true;
    }
}

[678. Valid Parenthesis String](https://leetcode.com/problems/valid-parenthesis-string/)

Medium

Companies:

 LinkedIn ✯   Amazon ✯   Facebook ✯   Google ✯   Yahoo ✯ 
Hint
Given a string s containing only three types of characters: '(', ')' and '*', return true if s is valid.

The following rules define a valid string:

Any left parenthesis '(' must have a corresponding right parenthesis ')'.
Any right parenthesis ')' must have a corresponding left parenthesis '('.
Left parenthesis '(' must go before the corresponding right parenthesis ')'.
'*' could be treated as a single right parenthesis ')' or a single left parenthesis '(' or an empty string "".
 

Example 1:

Input: s = "()"
Output: true
Example 2:

Input: s = "(*)"
Output: true
Example 3:

Input: s = "(*))"
Output: true
 

Constraints:

1 <= s.length <= 100
s[i] is '(', ')' or '*'.

Solution:
class Solution {
    public boolean checkValidString(String s) {
        int min = 0, max = 0; 
        
        for (int i = 0; i < s.length(); i++) {
            char ch = s.charAt(i);
            
            if (ch == '(') {
                min++; 
                max++; 
            } else if (ch == ')') {
                min--; 
                max--; 
            } else { 
                min--; 
                max++; 
            }

            
            if (min < 0) {
                min = 0;
            }

            
            if (max < 0) {
                return false;
            }
        }
        return min == 0;
    }
}

N meetings in one room

You are given timings of n meetings in the form of (start[i], end[i]) where start[i] is the start time of meeting i and end[i] is the finish time of meeting i. Return the maximum number of meetings that can be accommodated in a single meeting room, when only one meeting can be held in the meeting room at a particular time. 

Note: The start time of one chosen meeting can't be equal to the end time of the other chosen meeting.

Examples :

Input: start[] = [1, 3, 0, 5, 8, 5], end[] =  [2, 4, 6, 7, 9, 9]
Output: 4
Explanation: Maximum four meetings can be held with given start and end timings. The meetings are - (1, 2), (3, 4), (5,7) and (8,9)
Input: start[] = [10, 12, 20], end[] = [20, 25, 30]
Output: 1
Explanation: Only one meetings can be held with given start and end timings.
Input: start[] = [1, 2], end[] = [100, 99]
Output: 1
Constraints:
1 ≤ n ≤ 105
0 ≤ start[i] < end[i] ≤ 106

Expected Complexities
Company Tags
[Flipkart][Amazon][Microsoft][MakeMyTrip][Cisco]

Solution:


class Solution {
    // Function to find the maximum number of meetings that can
    // be performed in a meeting room.
    class Data {
        public int start,end,position;
        public Data(int start,int end,int position){
            this.start = start;
            this.end = end;
            this.position = position;
        }
    }
    public int maxMeetings(int start[], int end[]) {
        
        int len = start.length;
        List<Data> lst = new ArrayList<>();
        for(int i = 0;i<len;i++){
            int start1 =  start[i];
            int end1 = end[i];
            int position1 = i+1;
            lst.add(new Data(start1,end1,position1));
            
        }
        Collections.sort(lst,(a,b)-> (a.end-b.end));
        // lst.stream().forEach(ele->{
        //     System.out.println(ele.start+" "+ele.end+" "+ele.position);
        // });
        
        int[] ret = new int[len];
        int free = lst.get(0).end;
        int count = 1;
        ret[0] = lst.get(0).position;
        for(int i = 1;i<len;i++){
            if(lst.get(i).start > free){
                free = lst.get(i).end;
                count = count+1;
                ret[i] = lst.get(i).position;
            }
        }
        return count;
    }
}

[55. Jump Game](https://leetcode.com/problems/jump-game/)
Solved
Medium
Topics
Companies:
 Amazon ✯   Facebook ✯   Apple ✯   DoorDash ✯   Flipkart ✯   Google   Bloomberg   Qualtrics   Salesforce  

You are given an integer array nums. You are initially positioned at the array's first index, and each element in the array represents your maximum jump length at that position.

Return true if you can reach the last index, or false otherwise.

 

Example 1:

Input: nums = [2,3,1,1,4]
Output: true
Explanation: Jump 1 step from index 0 to 1, then 3 steps to the last index.
Example 2:

Input: nums = [3,2,1,0,4]
Output: false
Explanation: You will always arrive at index 3 no matter what. Its maximum jump length is 0, which makes it impossible to reach the last index.
 

Constraints:

1 <= nums.length <= 104
0 <= nums[i] <= 105

Solution:
class Solution {
    public boolean canJump(int[] nums) {
        int max = 0,count = 0;
        if(nums.length == 1)
            return true;
        for(int i =0;i<nums.length;i++){
            if(max < i)
                return false;
            max = Math.max(max,i + nums[i]);
     
        }
        return true;
        
    }
}

[45. Jump Game II](https://leetcode.com/problems/jump-game-ii/)
Solved
Medium
Topics
Companies:
 Amazon ✯   Apple ✯   Bloomberg ✯   Google ✯   DoorDash ✯   tiktok   Microsoft   Adobe   Tesla   payu  
You are given a 0-indexed array of integers nums of length n. You are initially positioned at nums[0].

Each element nums[i] represents the maximum length of a forward jump from index i. In other words, if you are at nums[i], you can jump to any nums[i + j] where:

0 <= j <= nums[i] and
i + j < n
Return the minimum number of jumps to reach nums[n - 1]. The test cases are generated such that you can reach nums[n - 1].

 

Example 1:

Input: nums = [2,3,1,1,4]
Output: 2
Explanation: The minimum number of jumps to reach the last index is 2. Jump 1 step from index 0 to 1, then 3 steps to the last index.
Example 2:

Input: nums = [2,3,0,1,4]
Output: 2
 

Constraints:

1 <= nums.length <= 104
0 <= nums[i] <= 1000
It's guaranteed that you can reach nums[n - 1].

Solution:
class Solution {
    public int jump(int[] nums) {
        int jumps = 0,left = 0,right = 0,len = nums.length;

        if(len == 1) return 0;

        while(right<len){
            int farthest = 0;
            for(int i = left;i<=right;i++){
                farthest = Math.max(farthest,i+nums[i]);
            }
            left = right+1;
            right = farthest;
            jumps = jumps+1;
            if(right == len-1)
                return jumps;
        }
        return jumps;
    }
}

Minimum Platforms

You are given the arrival times arr[] and departure times dep[] of all trains that arrive at a railway station on the same day. Your task is to determine the minimum number of platforms required at the station to ensure that no train is kept waiting.

At any given time, the same platform cannot be used for both the arrival of one train and the departure of another. Therefore, when two trains arrive at the same time, or when one arrives before another departs, additional platforms are required to accommodate both trains.

Examples:

Input: arr[] = [900, 940, 950, 1100, 1500, 1800], dep[] = [910, 1200, 1120, 1130, 1900, 2000]
Output: 3
Explanation: There are three trains during the time 9:40 to 12:00. So we need a minimum of 3 platforms.
Input: arr[] = [900, 1235, 1100], dep[] = [1000, 1240, 1200]
Output: 1
Explanation: All train times are mutually exclusive. So we need only one platform
Input: arr[] = [1000, 935, 1100], dep[] = [1200, 1240, 1130]
Output: 3
Explanation: All 3 trains have to be there from 11:00 to 11:30
Constraints:
1≤ number of trains ≤ 50000
0000 ≤ arr[i] ≤ dep[i] ≤ 2359
Note: Time intervals are in the 24-hour format(HHMM) , where the first two characters represent hour (between 00 to 23 ) and the last two characters represent minutes (this will be <= 59 and >= 0).

Expected Complexities
Company Tags
[Paytm][Amazon][Microsoft][D-E-Shaw][Hike][Walmart][Adobe][Google][Boomerang Commerce][Zillious][Atlassian]

Solution:


// User function Template for Java

class Solution {
    
    static int findPlatform(int arr[], int dep[]) {
        int len = arr.length;
        Arrays.sort(arr);
        Arrays.sort(dep);
        
        int i = 0,j = 0,count = 0,max = 0;
        while(i < len && j < len){
            if(arr[i] <= dep[j]){
                i++;
                count = count +1;
                
            }
            else{
                j++;
                count = count -1;
                
            }
            max = Math.max(max,count);
        }
        return max;
    }
}

Job Sequencing Problem

You are given two arrays: deadline[], and profit[], which represent a set of jobs, where each job is associated with a deadline, and a profit. Each job takes 1 unit of time to complete, and only one job can be scheduled at a time. You will earn the profit associated with a job only if it is completed by its deadline.

Your task is to find:

The maximum number of jobs that can be completed within their deadlines.
The total maximum profit earned by completing those jobs.
Examples :

Input: deadline[] = [4, 1, 1, 1], profit[] = [20, 10, 40, 30]
Output: [2, 60]
Explanation: Job1 and Job3 can be done with maximum profit of 60 (20+40).
Input: deadline[] = [2, 1, 2, 1, 1], profit[] = [100, 19, 27, 25, 15]
Output: [2, 127]
Explanation: Job1 and Job3 can be done with maximum profit of 127 (100+27).
Input: deadline[] = [3, 1, 2, 2], profit[] = [50, 10, 20, 30]
Output: [3, 100]
Explanation: Job1, Job3 and Job4 can be completed with a maximum profit of 100 (50 + 20 + 30).
Constraints:
1 ≤ deadline.size() == profit.size() ≤ 105
1 ≤ deadline[i] ≤ deadline.size()
1 ≤ profit[i] ≤ 500

Expected Complexities
Company Tags
[Flipkart][Accolite][Microsoft]

Solution:

class Solution {

    public ArrayList<Integer> jobSequencing(int[] deadline, int[] profit) {
        // code here
        int n=profit.length;
        int [][]jobs= new int[n][2];
        for(int i=0;i<n;i++){
            jobs[i][0]=deadline[i];
            jobs[i][1]=profit[i];
        }
        
        Arrays.sort(jobs, (a,b)-> Integer.compare(b[1],a[1]));
        int maxDeadline = 0;
        for (int i = 0; i < n; i++) {
            maxDeadline = Math.max(maxDeadline, jobs[i][0]);
        }
        
        boolean[] slot = new boolean[maxDeadline + 1];
        int count = 0, totalProfit = 0;

       
        for (int i = 0; i < n; i++) {
            int d = jobs[i][0];
            for (int j = d; j > 0; j--) {
                if (!slot[j]) {
                    slot[j] = true;
                    count++;
                    totalProfit += jobs[i][1];
                    break;
                }
            }
        }
        ArrayList<Integer> result = new ArrayList<>();
        result.add(count);
        result.add(totalProfit);
        return result;
    }
}

[135. Candy](https://leetcode.com/problems/candy/)

Hard

Companies:
 Amazon ✯   Adobe ✯   Apple ✯   Bloomberg ✯   Flipkart ✯   Goldman Sachs   Google   IBM   Infosys   Microsoft   Uber   Walmart   Cognizant   TCS   Arcesium   Morgan Stanley   Larsen & Toubro Infotech (LTI)   OYO   Think Future Technologies   codezero2pi 

There are n children standing in a line. Each child is assigned a rating value given in the integer array ratings.

You are giving candies to these children subjected to the following requirements:

Each child must have at least one candy.
Children with a higher rating get more candies than their neighbors.
Return the minimum number of candies you need to have to distribute the candies to the children.

 

Example 1:

Input: ratings = [1,0,2]
Output: 5
Explanation: You can allocate to the first, second and third child with 2, 1, 2 candies respectively.
Example 2:

Input: ratings = [1,2,2]
Output: 4
Explanation: You can allocate to the first, second and third child with 1, 2, 1 candies respectively.
The third child gets 1 candy because it satisfies the above two conditions.
 

Constraints:

n == ratings.length
1 <= n <= 2 * 104
0 <= ratings[i] <= 2 * 104

Solution:
class Solution {
    public int candy(int[] ratings) {
        int len = ratings.length;

        int i = 1,sum = 1;
        while(i<len){
            if(ratings[i] == ratings[i-1]){
                i++;
                sum += 1;
                continue;
            }
            int peak = 1;
            while(i < len && ratings[i] > ratings[i-1]){
                peak += 1;
                sum += peak;
                i++;
            }
            int down = 1;
            while(i<len && ratings[i] < ratings[i-1]){
                
                sum += down;
                i++;
                down += 1;
            }
            if(down > peak){
                sum += down - peak;
            }

        }
        return sum;
    }
}

[57. Insert Interval](https://leetcode.com/problems/insert-interval/)

Medium

Companies:
 Google ✯   LinkedIn ✯   Facebook ✯   Amazon ✯   Robinhood ✯  
Hint
You are given an array of non-overlapping intervals intervals where intervals[i] = [starti, endi] represent the start and the end of the ith interval and intervals is sorted in ascending order by starti. You are also given an interval newInterval = [start, end] that represents the start and end of another interval.

Insert newInterval into intervals such that intervals is still sorted in ascending order by starti and intervals still does not have any overlapping intervals (merge overlapping intervals if necessary).

Return intervals after the insertion.

Note that you don't need to modify intervals in-place. You can make a new array and return it.

 

Example 1:

Input: intervals = [[1,3],[6,9]], newInterval = [2,5]
Output: [[1,5],[6,9]]
Example 2:

Input: intervals = [[1,2],[3,5],[6,7],[8,10],[12,16]], newInterval = [4,8]
Output: [[1,2],[3,10],[12,16]]
Explanation: Because the new interval [4,8] overlaps with [3,5],[6,7],[8,10].
 

Constraints:

0 <= intervals.length <= 104
intervals[i].length == 2
0 <= starti <= endi <= 105
intervals is sorted by starti in ascending order.
newInterval.length == 2
0 <= start <= end <= 105

Solution:
class Solution {
    public int[][] insert(int[][] intervals, int[] newInterval) {

        int len = intervals.length;
        List<int[]> lst = new ArrayList<>();
        // int[][] ret = new int[len][len];
        int i = 0;
        while(i<len && intervals[i][1] < newInterval[0]){

            lst.add(intervals[i]);
            i++;
        }


        while(i<len && intervals[i][0] <= newInterval[1]){
            newInterval[0] = Math.min(intervals[i][0],newInterval[0]);       
            newInterval[1] = Math.max(intervals[i][1],newInterval[1]);
            i++;   
        }
        lst.add(newInterval);
        
        while(i<len){
            lst.add(intervals[i]);
            i++;
        }
        return lst.toArray(new int[lst.size()][]);
    }
}

[56. Merge Intervals](https://leetcode.com/problems/merge-intervals/)

Medium

Companies:
 Facebook ✯   Amazon ✯   Google ✯   Bloomberg ✯   Salesforce ✯   Apple   Microsoft   Uber   Adobe   IBM   LinkedIn   Snapchat   Walmart Global Tech   VMware   Oracle   Yandex   Shopee   Twitter   Cisco   Intuit   Nvidia   Morgan Stanley   ByteDance   tiktok   GEICO  
Given an array of intervals where intervals[i] = [starti, endi], merge all overlapping intervals, and return an array of the non-overlapping intervals that cover all the intervals in the input.

Example 1:

Input: intervals = [[1,3],[2,6],[8,10],[15,18]]
Output: [[1,6],[8,10],[15,18]]
Explanation: Since intervals [1,3] and [2,6] overlap, merge them into [1,6].
Example 2:

Input: intervals = [[1,4],[4,5]]
Output: [[1,5]]
Explanation: Intervals [1,4] and [4,5] are considered overlapping.
 

Constraints:

1 <= intervals.length <= 104
intervals[i].length == 2
0 <= starti <= endi <= 104

Solution:
class Solution {
    public int[][] merge(int[][] intervals) {
        int len = intervals.length;
        List<int[]> ret = new ArrayList<>();


        if(len == 0) return ret.toArray(new int[0][]);

        Arrays.sort(intervals,(a,b)->{
            return a[0] - b[0];
        });

        int start = intervals[0][0];
        int end = intervals[0][1];

        for(int[] it : intervals){
            if(it[0] <= end){
                end = Math.max(end,it[1]);
            }
            else{
                ret.add(new int[]{start,end});
                start = it[0];
                end = it[1];
            }
        }

        ret.add(new int[]{start,end});
        return ret.toArray(new int[ret.size()][]);
    }
}

[435. Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/)

Medium

Companies:
 Facebook ✯   Expedia Group ✯   Oracle ✯   Samsung ✯   NCR Corporation ✯   Amazon   Google   Microsoft  
Given an array of intervals intervals where intervals[i] = [starti, endi], return the minimum number of intervals you need to remove to make the rest of the intervals non-overlapping.

Note that intervals which only touch at a point are non-overlapping. For example, [1, 2] and [2, 3] are non-overlapping.

 

Example 1:

Input: intervals = [[1,2],[2,3],[3,4],[1,3]]
Output: 1
Explanation: [1,3] can be removed and the rest of the intervals are non-overlapping.
Example 2:

Input: intervals = [[1,2],[1,2],[1,2]]
Output: 2
Explanation: You need to remove two [1,2] to make the rest of the intervals non-overlapping.
Example 3:

Input: intervals = [[1,2],[2,3]]
Output: 0
Explanation: You don't need to remove any of the intervals since they're already non-overlapping.
 

Constraints:

1 <= intervals.length <= 105
intervals[i].length == 2
-5 * 104 <= starti < endi <= 5 * 104

Solution:
class  Data {
        int start,end;
        public Data(int start,int end){
            this.start =start;
            this.end = end;
        }
    }
class Solution {
    
    
    public int eraseOverlapIntervals(int[][] intervals) {
        int len = intervals.length;
        int cLen = intervals[0].length;
        List<Data> lst = new ArrayList<>();

        for(int i = 0;i<len;i++){
            
                int start = intervals[i][0];
                int end = intervals[i][1];
                lst.add(new Data(start,end));

            
        }
        Collections.sort(lst,(a,b) -> a.end-b.end);
       
        int free = lst.get(0).end,count = 1;
        for(int i = 1;i<len;i++){
            if(lst.get(i).start >= free){
                count = count+1;
                free = lst.get(i).end;
            }
        }
        return len-count;
    }
}