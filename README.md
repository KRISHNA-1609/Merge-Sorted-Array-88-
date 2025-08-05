# Merge-Sorted-Array-88-
class Solution {
    public void merge(int[] nums1, int m, int[] nums2, int n) {
        int i = m-1;
        int j= n-1;
        int x = m+n-1; //largest element of sorted array

        while(i>=0 && j>=0){
            if(nums1[i]>nums2[j]){
                nums1[x] = nums1[i];
                x--; i--;
            }
            else{
                nums1[x] = nums2[j];
                x--; j--;
            }
        }

        while(j>=0){
            nums1[x] = nums2[j];
            j-- ; x--;
        }

    }
    public static void main(String [] args){
        int m = 3;
        int n= 3;
        int nums1[] = new int[] {1,2,3,0,0,0};
        int nums2[] = new int[] {2,5,6};
        Solution S = new Solution();
       S.merge(nums1 , m ,nums2 , n);
        for(int i=0;i<nums1.length;i++){
            System.out.print(nums1[i]+" ");
        }
        
    }
}
