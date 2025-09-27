# Binary-Search-Java
Binary Search Java
public class BInarySearchArrays {
    public static int BinarySearch(int arr[], int key){
        int start = 0;
        int end = arr.length - 1;
        while(start <= end){
            int mid = (start + end  ) /2;

            //comparion 
            if(arr[mid] == key){ //found
                return mid;
            }
            if(arr[mid] < key){ //right 
                start = mid + 1;
                
            } else {
                end = mid - 1;
            }
        }
        return -1;
    }
    public static void main(String[] args) {
        int arr[] = {2,3,4,5,6,7,8,9};
        int key = 5; 
        System.out.println("key found at index :" + BinarySearch(arr, key));
    }
    
}
// output Key found at index 
3 
