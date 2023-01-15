### 1. Given an integer array nums and an integer val, remove all occurrences of val in nums [in-place](https://en.wikipedia.org/wiki/In-place_algorithm). The relative order of the elements may be changed.

Input: nums = [3,2,2,3], val = 3
Output: 2, nums = [2,2,_,_]
Explanation: Your function should return k = 2, with the first two elements of nums being2. It does not matter what you leave beyond the returned k (hence they are underscores).

    class Solution {
     public int removeElement(int[] nums, int val) {
       int left_most_index = 0;
         for (int i = 0; i < nums.length; i++) {
            if (nums[i] != val) {
                nums[left_most_index++] = nums[i];
            }
        }
        return left_most_index;  
     }
    }

### 2. Reduce Array Size to The Half (Duplicate number using HashMap and HashSorting) 

You are given an integer array arr. You can choose a set of integers and remove all the occurrences of these integers in the array.
Return the minimum size of the set so that at least half of the integers of the array are removed.
Example 1:
Input: arr = [3,3,3,3,5,5,5,2,2,7]
Output: 2
Explanation: Choosing {3,7} will make the new array [5,5,5,2,2] which has size 5 (i.e. equal to half of the size of the old array). Possible sets of size 2 are {3,5},{3,2},{5,2}. Choosing set {2,7} is not possible as it will make the new array [3,3,3,3,5,5,5] which has a size greater than half of the size of the old array.
Example 2:
Input: arr = [7,7,7,7,7,7]
Output: 1   Explanation: The only possible set you can choose is {7}. This will make the new array empty.

    public int minSetSize(int[] a) {
        Map<Integer, Integer> m = new HashMap<>();
        for (int n : a) 
            m.put(n, m.getOrDefault(n, 0) + 1);
        PriorityQueue<Integer> pq = new PriorityQueue<>((c, d) -> d - c);
        for (int n : m.keySet()) pq.offer(m.get(n));
        int res = 0, sum = 0;
        while(!pq.isEmpty()){
            sum += pq.poll();
            res++;
            if (sum >= (a.length + 1) / 2) return res;
        }
        return 0;
    }

### 3. find subarray which has max sum 
    class GFG {
	static int maxSubArraySum(int a[], int size)
	{
		int max_so_far = Integer.MIN_VALUE,
		max_ending_here = 0,start = 0,
		end = 0, s = 0;
		for (int i = 0; i < size; i++)
		{
			max_ending_here += a[i];
			if (max_so_far < max_ending_here)
			{
				max_so_far = max_ending_here;
				start = s;
				end = i;
			}
			if (max_ending_here < 0)
			{
				max_ending_here = 0;
				s = i + 1;
			}
		}
		return (end - start + 1);
	} // Driver code
	public static void main(String[] args)
	{
		int a[] = { -2, -3, 4, -1, -2, 1, 5, -3 };
		int n = a.length;
		System.out.println(maxSubArraySum(a, n));
	}
    }

### 4. Find First and Last Position of Element in Sorted Array
Input: nums = [5,7,7,8,8,10], target = 8
Output: [3,4]
Input: nums = [5,7,7,8,8,10], target = 6
Output: [-1,-1]
Input: nums = [], target = 0
Output: [-1,-1]

`    class Solution {`
    `public int[] searchRange(int[] nums, int target) {`
        
        `if(nums.length == 0){return new int[] {-1,-1};}`
        `//if array is sorted=> find mid of the element check if its less or equal than target `
        `int midIndex = nums.length/2;`
        `if(midIndex < target)// check midIndex to (nums.length -1)`
        `{`
            `return Solution.halfSort(midIndex, nums.length -1, nums, target);`
        `}`
        `else if(midIndex >= target)// check 0 to midIndex`
        `{`
            `return Solution.halfSort(0, midIndex, nums, target);`
        `}`
    `return new int[] {-1,-1};`
    `}`
    `public static int[] halfSort(int start, int end, int[] nums, int target){`
        `int count1 =0, count2=0;`
        `int s=0, e=0;`
        `for(int i=start; i <= end; i++){`
            `if(nums[i] == target && count1 == 0){`
                `count1++;`
                `s= i;`
            `}else if(nums[i] == target && count2 == 0){`
                `count2++;`
                `e= i;`
            `}`
        `}`
    `if(s==0 && e==0){return new int[] {-1,-1};}`
        `return new int[] {s, e};`
    `}`
    `}`
