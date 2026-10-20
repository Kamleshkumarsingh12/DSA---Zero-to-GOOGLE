https://leetcode.com/problems/find-the-highest-altitude/description/

class Solution {
    public int largestAltitude(int[] gain) {
        int max = 0;
        int n = gain.length;
        int sum = 0;
        for(int i=0;i<n;i++)
        {
            sum += gain[i];
            max = Math.max(max,sum);
        }
        if(max <=0 ){
            return 0;
        }
        return max;
    }
}


You can also do this using prefix sum array. Create a prefix array, now check the max positive value from the array, that is your answer. 
If there is not positive number in the array, just return 0, as it is the starting altitude.
